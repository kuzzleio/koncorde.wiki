**Table of Contents**

- [General principles](#general-principles)
  - [Registration lifecycle](#registration-lifecycle)
  - [Named indexes](#named-indexes)
  - [Filters unique identifiers](#filters-unique-identifiers)
- [Koncorde Classes](#koncorde-classes)
  - [Standardizer](#standardizer)
  - [Transformer](#transformer)
    - [Koncorde's philosophy](#koncordes-philosophy)
    - [The problem](#the-problem)
    - [Koncorde's solution](#koncordes-solution)
    - [So... the Transformer class](#so-the-transformer-class)
  - [Engine](#engine)
- [Matching Algorithms](#matching-algorithms)
  - [equals](#equals)
  - [exists](#exists)
  - [geoBoundingBox, geoDistance, geoDistanceRange, geoPolygon](#geoboundingbox-geodistance-geodistancerange-geopolygon)
  - [range](#range)
  - [regexp](#regexp)
  - [not xxx](#not-xxx)

# General principles

This section shows an overview of how Koncorde works. Each part will then be detailed in dedicated paragraphs.

## Registration lifecycle

When registering a search filter, Koncorde does the following, in that order: standardize, normalize, store.

* `standardize`: handled by the `Standardizer` class. Koncorde here parses and sanitizes the search filters. In short, this part makes sure that the search filters are well-formed, and it prepares them to be transformed;
* `normalize`: handled by the `Transformer` class. Search filters will be normalized in an usable and optimized form, ready to be stored;
* `store`: handled by the `Engine` class, which acts both as a filters repository and as Koncorde's matching engine.

## Named indexes

Koncorde v4 manages named indexes. By default, filters are stored in a default index, but users can instead choose to store them in independant, isolated indexes, through the `index` option.  
If multiple indexes are used, data matching must target a named index in particular: multi-indexes matching is not supported by Koncorde.

In Koncorde, named indexes are managed directly in the main class: each named index has a dedicated `Engine` instance linked to it, meaning an independant storage space, and an independant data matching class.

## Filters unique identifiers

A word about filter unique identifiers (filter ID throughout the rest of this document).  
A filter ID is a hash of the provided search filters _after_ they have been normalized (by the `Transformer` class), and the named index associated to it.  
Moreover, filters are normalized in such a way that differently written yet equivalent filters generate the same identifier.  
This feature is an important asset for Kuzzle, as it allows users listening to the same thing to be regrouped in the same "room", even if the provided filters are written differently.

**Example:**

These 2 filters will match the exact same data, and Koncorde will generate the same ID for both of them:

```json
{
  "and": [
    { "equals": { "firstname": "Grace" } },
    { "exists": { "field": "hobby" } }
  ]
}
```

```json
{
  "not": {
    "or": [
      { "not": { "in": { "firstname": [ "Grace" ] } } },
      { "not": { "exists": "hobby" } }
    ]
  }
}
```

# Koncorde Classes

## Standardizer

The role of the `Standardizer` class is easy to understand and to explain: it's the Koncorde language parser.

When registering a new search filter, it's called to make sure that the filter is well-formed. It does strict and extensive tests so that further parts of Koncorde can trust the content of the filter.

In Koncorde v4, it also constantly keeps track of the examined filter path in order to throw errors pointing to the exact place where a problem was found.

When called, the standardizer returns a new object to prevent mutation of the original object: the submitted filter can be changed and adapted to make the normalization easier.

For instance, the `in` keyword in the Koncorde DSL does not, in fact, exist.  
When submitting a filter containing that keyword, the standardizer decomposes it in a succession of `equals` keywords.

**Example:**

This filter: 

```json
{
  "and": [
    { "exists": "foo" },
    { "in": { "bar": [ "accepted", "values" ] } }
  ]
}
```

Will be standardized like this:

```json
{
  "and": [
    { "exists": "foo" },
    { 
      "or": [ 
        { "equals": { "bar": "accepted" } }, 
        { "equals": { "bar": "values" } }
      ]
    }
  ]
}
```

This is just an example of what the standardizer does.

## Transformer

To get what this class does, you must first understand where Koncorde's performances come from, its very philosophy.  

In other words, this class is the heart of Koncorde. So you're in for a ride here.

### Koncorde's philosophy

The main idea behind Koncorde is to have data matching algorithms with logarithmic complexity (ideal situation), or nearing that, as much as possible.  
Meaning that adding new filters should decrease Koncorde's performances as little as possible, and the more you add search filters, the less you decrease matching performances.

This also means that, when matching data against filters, Koncorde does not do individual matching: it does not check filter by filter if it matches or not.  
Instead, it takes the data, extracts the data fields that have conditions on them, and tests them using mass-matching strategies.

Except for regexes. If it was only for me, `regexp` wouldn't be in Koncorde's API, because the best time-complexity you can get with those is O(n). And this absolutely does not fit well with how Koncorde performs for... well... absolutely everything else. I would have preferred some kind of fuzzy search instead.

But I digress. Let's forget about regexes here, and focus on the rest.

### The problem

Mass-matching is all well and good, and simple to understand for each individual keyword (matching algorithms will be detailed below), but there is a twist: how to deal with complex filters featuring boolean operands (and/or/not)?

Search engines do not have that problem: they have parsers & optimizers analyzing search filters, and the computational time taken for that is always a lot less than the one needed to actually fetch data.  
But Koncorde is a reverse search engine: it needs to actually index search filters in a very efficient manner.

For instance, how to efficiently index and match filters such as this one?

```json
{
  "and": [
    { "exists": "foo" },
    { 
      "or": [ 
        { "equals": { "bar": "accepted" } }, 
        { "equals": { "bar": "values" } } 
      ]
    },
    { 
      "not": {
        "range": {
          "qux": { "gt": 0, "lte": 1000 }
        }
      }
    }
  ]
}
```

Knowing if 1 keyword matches the provided data is easy, but how to efficiently match complex search filters including keywords that must match, with others that must NOT match, with perhaps conditions such as "oh, this one can match, but if it doesn't and if that other keyword matches, then it's good too"?

Let's take a moment to let that sink.

Now, add hundreds, thousands or more of those filters, all with different forms, different sequences of and/or/not, all indexed together. 

How to match them all with as few operations as possible, in order to get decent performances?

### Koncorde's solution

Koncorde "normalizes" filters, meaning that it transforms them to make sure that they all conform to the exact same configuration. In other words, Koncorde translates search filters into their canonical form.

And the canonical form used by Koncorde is the [Disjunctive Normal Form (DNF)](https://en.wikipedia.org/wiki/Disjunctive_normal_form).

Writing something in DNF means that you have disjunctions of conjunctions, i.e. everything is a group of AND conditions linked with ORs.

Example: `(A AND B) OR (B AND C) OR D OR (NON-C AND E AND F)`

This form suits Koncorde really nicely.  
Because when you register a complex filter such as the one above, you get a succession of smaller, independant filters.  
If at least 1 of these smaller filters matches the provided data, then the whole filter matches, you don't have to worry about the other conditions.

If you read Koncorde's code, you will see a lot of "filters", "subfilters", and "conditions".

Now is the best time to explain those terms:

* filter: the whole filter, as submitted by a user. Internally, Koncorde does not really use them.
* subfilter: a part of the filter's DNF (e.g. `(A AND B)` is a subfilter). If at least 1 subfilter matches, then the filter matches
* condition: a single keyword to match (e.g. `A` is a single condition)

Obviously, that is how a filter unique ID can be computed by Koncorde: by normalizing different -yet equivalent- filters in DNF, Koncorde gets the same set of subfilters and conditions. By hashing that, we get the same ID, whatever how the filter is written.

Added bonus: with DNFs, many filters may share the same subfilters. And conditions.  
As with filters, Koncorde computes a hash for subfilters, and for conditions, meaning that filters with identical subfilters/conditions will share resources, minimalizing the amount of verifications Koncorde has to perform.

### So... the Transformer class

The `Transformer` class role is to transform a filter in DNF.

Now, the fun part: conversion to DNF is a NP-hard problem. Meaning that trying to do that is very costly, as in mathematically proven costly.

Enters the ESPRESSO algorithm. It's an old thing from the 80s, created by the Berkeley University. It was made to solve circuit-logic related problems.  
In a nutshell, what it does is this: you give it a complete truth table of the conditions and their boolean relations, and in return, it gives you the minimal DNF it can find, using heuristics.

It is NOT the proven minimal DNF, and it does not guarantee that. But it's consistent, reliable, and the returned DNF is as minimal as it can get within a reasonable amount of computational time.

More about the ESPRESSO algorithm here: https://en.wikipedia.org/wiki/Espresso_heuristic_logic_minimizer

The original ESPRESSO code has been dusted off, adapted to modern C compilers, and it has been given a Node.js bridge here by yours truly: https://www.npmjs.com/package/espresso-logic-minimizer

So, now we can detail what the Transformer class really does... at last:

* it takes the filter standardized by the `Standardizer` class
* it builds the corresponding truth table 
* it feeds ESPRESSO with it
* it rebuilds the filter in DNF using the information returned by ESPRESSO

The return value of the `Transformer` class is a `JSONObject[][]`: an array of arrays of JSON objects.

If we take the DNF example above:
`(A AND B) OR (B AND C) OR D OR (NON-C AND E AND F)`

The Transformer return value would be:
`[[A, B], [B, C], [D], [!C, E, F]]`

## Engine

The `Engine` class stores normalized filters, and contains matchers used when invoking `Koncorde.test()`.

If you carefully read the section about the `Transformer` class (if not, then do it), then what it does will seem quite straightforward: it stores filters, subfilters and conditions in maps. Each of these objects has an associated unique ID.

The relationship between these objects is as follows:

```
FILTERS  <-(n, n)-> SUBFILTER <-(n, n)-> CONDITION 
```

Meaning:

* Each filter can have many associated subfilters
* Each subfilter can pertain to many filters, and can have many associated conditions
* Each condition can pertain to many subfilters


**HERE COMES A NEW CHALLENGER!**

```
CONDITION <-(n, n)-> FIELD/OPERANDS PAIRS
```

Ok, the badly named "field/operands pairs". It's only a container associating data fields to be tested, with all the conditions related to them.  
This structure is used when matching data. Actually, its the entrypoint for matching data.

Earlier in this document, we said that when testing submitted data, Koncorde extracts all of its fields with test conditions associated to them, and then proceeds to test them.  

This is the role of the field/operands pairs structure: for each known data field, it associates a list of keywords to be tested and, for each one of them, the list of values to match:

```
Data Field "foo.bar"
    |- Keyword: exist
        |- 'foo'
        |- 'bar'
        |- ...
    |- Keyword: geoBoundingBox
        |- ...
    |- Keyword: ...
Data Field "ohnoes"
    |- ...
```

Let's summarize, step by step, what goes on when Koncorde matches data:

* it flattens the data object: keys such as `{ foo: { bar: { baz: 'qux' } } }` are transformed into `'foo.bar.baz': 'qux'`
* `Engine` then takes the flattened object, and uses the field/operand structure to extract the data fields to be tested
* `Engine` then runs all the tests associated with the found keys, using mass-matching algorithms. Mass-matching means that, for each field tested, and for each Koncorde keyword to test on that field, a matching algorithm is executed, returning in one go the list of condition IDs that match
* Every time a condition matches, Koncorde knows what subfilters are related to it. For each corresponding subfilter, Koncorde increases the number of matched conditions
* When the matching sequence ends, Koncorde gets the list of subfilters that have all their conditions matched, and discards the rest
* For each completely matched subfilter, Koncorde retrieves the list of associated filter IDs. Remember: for a filter to match, it requires only one of its subfilter to match, thanks to DNF
* Koncorde then returns the list of matched filter IDs

And... we're done. Really. If you get all of this, then you know how Koncorde works.

# Matching Algorithms

The last part remaining of this document is the list of matching algorithms, and their associated time-complexity.

This section is made to help you understand how the different matchers work.

All matchers (except for `regexp`) are meant to be used with large numbers of test values. Meaning that given an entry value to be tested, these matchers are able to determine which indexed conditions mattch it.

## equals

Find exact matches of a value.

### Algorithm

Nothing to see here: indexed values are simply stored in a Javascript Map. There can only be 1 condition matching for any tested field.

### Complexity

O(log n)


## exists

Find if a field or a value exists in an object or in an array.

### Algorithm

Similar to `equals`, this matcher is also an easy one. 

**Object fields:**

Field names to test are stored in a JS map. For each object to test in the provided data, we check what keys are in the stored names, and validate associated conditions that way.

**Array values:**

Similar to object fields: for each array to test, each of its values is tested against the indexed conditions, whose values are also stored in a JS map.

### Complexity

Object fields: 

`O(n log m)` with `n` the number of document keys and `m` the number of fields to test.

Array values:

`O(n log m)` with `n` the number of array values, and `m` the number of values to test.


## geoBoundingBox, geoDistance, geoDistanceRange, geoPolygon

Geofencing matching using, respectively, a rectangle, a circle, a donut or a polygon shape.

### Algorithm

All those keywords are (almost) tested the exact same way.

Geoshapes submitted to Koncorde are indexed using a [R\* Tree](https://en.wikipedia.org/wiki/R*_tree).

R\* Trees are interesting objects: they are trees indexing rectangles on a 2D plane. Indexing a new shape is quite fast, but not as much as searching through it: looking for rectangles enclosing a provided geopoint is an O(log n) operation.  

The NPM module in charge of that index is our very own [boost-geospatial-index](http://github.com/kuzzleio/boost-geospatial-index).  This module handles Koncorde's geofencing capabilities, and was written exclusively for Koncorde, so I'll describe here its behavior.  

boost-geospatial-index is a Node.js module bridging the C++ boost library, which very conveniently includes a ready to use R\* Tree index. R\* Trees normally don't know nothing about geographic, it's pure 2D space, but C++ boost also features geodistance computing capabilities, with multiple available algorithms.  
For our needs, we opted for Andoyer, a middle-ground between Haversine (fast, imprecise), and Vincenty (slow, very precise).  
boost-geospatial-index has a precision of less than 1 meter, which is sufficient for our needs.

Back to R\* Trees. Since they only store rectangles, we need to compute a [Minimum Bounding Rectangle (MBR)](https://en.wikipedia.org/wiki/Minimum_bounding_rectangle) for each non-rectangle object.  
This means that we actually only index rectangles enclosing the original object in a R\* Tree.  

When searching for shapes containing a queried geopoint, boost-geospatial-index performs two passes: 

1. get all the rectangles containing the geopoint in the R\* Tree (O(log n), with `n` the number of indexed geoshapes)
2. for each of those rectangles, boost-geospatial-index retrieves the original geoshape, and verifies if the point is actually inside the shape (O(m), with `m` the number of matched rectangles)


Ok. Now, back to Koncorde itself.  
Each data field registered to Koncorde will have its own R\* Tree index (i.e. a boost-geospatial-index instance), and each tree can hold any number of geoshapes to be matched.

Example:

```
import { Koncorde } from 'koncorde';

const k = new Koncorde();

// Creates a new R\* Tree for the "foo" data field:
k.register({ 
  geoBoundingBox: {
    foo: {
      topLeft: { lat: 43.5810609, lon: 3.8433703 },
      bottomRight: { lat: 43.6331979, lon: 3.9282093 }
    }
  }
});

// Uses the same R\* Tree already created for the "foo" data field, even though we
// are now indexing a different geoshape
k.register({ 
  geoDistance: {
    foo: {
      lat: 51.5029017,
      lon: -0.1606903
    },
    distance: '10km'
  }
});

// Creates a new R\* Tree for the "bar" data field
k.register({ 
  geoDistance: {
    bar: {
      lat: 51.5029017,
      lon: -0.1606903
    },
    distance: '10km'
  }
});
```

### Complexity

**geoBoundingBox**

`O(log n)` with `n` the number of indexed shapes

**geoDistance, geoDistanceRange, geoPolygon**

`O(m log n)` with `m` the number of matched MBRs (first pass), and `n` the number of indexed MBRs

## range

Matches numbers between a provided range (can be inclusive or exclusive).

### Algorithm

Uses an interval binary search tree, implemented by the [@flatten-js/interval-tree](https://www.npmjs.com/package/@flatten-js/interval-tree) NPM module.

### Complexity

`O(log n)`, with `n` the number of indexed ranges

## regexp

Matches a string against regular expressions

### Algorithm 

None, we can't index regular expressions. -_-

### Complexity

`O(n)` ftfw

## not xxx

"Abandon hope all ye who enter here"  
~ Dante, _The Divine Comedy_

As seen with the previous matchers, searching for something is quite simple.  
But searching for NOT something is costly.

For almost all "not" algorithms, Koncorde first matches the value, then flag all subfilters that ARE NOT including the matched conditions.

### not equals

O(n), with `n` the number of indexed values: Koncorde has to scan the indexed values, and flag all conditions whose values do not match the provided data

### not exists

O(n), with `n` the number of indexed values: Koncorde has to scan all the indexed field names or array values, to flag the conditions not matching the provided data

### not geoBoundingBox

O(n * log n), with `n` the number of indexed values: Koncorde first needs to get the matching geoBoundingBoxes, then it scans all indexed geoshapes to flag those that weren't matching

### not geoDistance/geoDistanceRange/geoPolygon

O(n * m * log n), with `n` the number of indexed values and `m` the number of matching MBRs: Koncorde first needs to get the matching geoshapes, then it scans all indexed geoshapes to flag those that weren't matching

### not range

O(log n), with `n` the number of indexed values: SURPRISE! Here we got a bit clever: "not range" filters are indexed using inverted ranges, so there is no change here 

### not regexp

O(n), with `n` the number of indexed values: welp, no change here, but only because matching regexp is idiotic to start with

