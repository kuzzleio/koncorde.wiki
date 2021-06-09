This section documents how to write and use Koncorde filters.

**Table of Contents**

- [Keywords](#keywords)
  - [equals](#equals)
  - [exists](#exists)
  - [geoBoundingBox](#geoboundingbox)
  - [geoDistance](#geodistance)
  - [geoDistanceRange](#geodistancerange)
  - [geoPolygon](#geopolygon)
  - [in](#in)
  - [missing](#missing)
  - [range](#range)
  - [regexp](#regexp)
- [Operands](#operands)
  - [and](#and)
  - [bool](#bool)
  - [not](#not)
  - [or](#or)

# Keywords

## equals

Matches attributes using strict equality.  
The tested attribute must be a scalar (number, string or boolean), and of the same type than the provided filter value.

### Syntax

```
equals: {
  <field name>: <value>
}
```

### Example

Given the following documents:

```javascript
{
  firstName: 'Grace',
  lastName: 'Hopper'
},
{
  firstName: 'Ada',
  lastName: 'Lovelace'
}
```

The following filter validates the first document:

```javascript
{
  equals: { firstName: 'Grace' }
}
```

## exists

Test for the existence of a key in an object, or of a scalar in an array.  

### Syntax

`exists: 'nested.field.path'`
(see [nested field syntax](https://github.com/kuzzleio/koncorde/wiki/Nested-Fields-&-Array-Values#nested-properties))

`exists: 'nested.array[value]'`
(see [array value syntax](https://github.com/kuzzleio/koncorde/wiki/Nested-Fields-&-Array-Values#array-values))

The following syntax is deprecated since Koncorde 1.2, and supported for backward compatibility only:

`exists: { field: 'nested.field.path' }`


### Example

Given the following documents:

```javascript
{
  firstName: 'Grace',
  lastName: 'Hopper',
  city: 'NYC',
  hobby: ['compiler', 'COBOL'],
  alive: false
},
{
  firstName: 'Ada',
  lastName: 'Lovelace',
  city: 'London',
  hobby: ['programming', 'algorithm']
}
```

The following filter validates the first document:

```javascript
{
  exists: 'alive'
}
```

And this filter validates the second document:

```javascript
{
  exists: 'hobby["algorithm"]'
}
```

## geoBoundingBox

Filter documents containing a geographical point confined within a provided bounding box:

![Illustration of geoBoundingBox](https://docs.kuzzle.io/geolocation/geoBoundingBox.png)

A bounding box is a 2D box that can be defined using either of the following formats:

* 2 geopoints, defining the top left (`topLeft` or `top_left`) and bottom right (`bottomRight` or `bottom_right`) corners of the box
* 4 distinct values defining the 4 box corners: `top` and `bottom` are latitudes, `left` and `right` are longitudes

The bounding box description must be stored in an attribute, named after the geographical point to be tested in future documents.

### Syntax

```
geoBoundingBox: { 
  <geopoint field name>: {
    <bounding box description>
  } 
}
```

### Bounding box description

All of the following syntaxes below are accepted, and they describe the same bounding box, with the following properties:

* top-left corner of latitude `43.5810609` and longitude `3.8433703`
* bottom-right corner of latitude `43.6331979` and longitude `3.9282093`

```javascript
{
  top: 43.5810609,
  left: 3.8433703,
  bottom: 43.6331979,
  right: 3.9282093
}
```

```javascript
{
  topLeft: { lat: 43.5810609, lon: 3.8433703 },
  bottomRight: { lat: 43.6331979, lon: 3.9282093 }
}
```

```javascript
{
  top_left: "43.5810609, 3.8433703",
  bottom_right: "43.6331979, 3.9282093"
}
```

### Example

Given the following documents:

```javascript
{
  firstName: 'Grace',
  lastName: 'Hopper',
  location: {
    lat: 32.692742,
    lon: -97.114127
  }
},
{
  firstName: 'Ada',
  lastName: 'Lovelace',
  location: {
    lat: 51.519291,
    lon: -0.149817
  }
}
```

The following filter will match the second document only:

```javascript
{
  geoBoundingBox: {
    location: {
      top: -2.939744,
      left: 52.394484,
      bottom: 1.180129,
      right: 51.143628
    }
  }
}
```

## geoDistance

Filter documents containing a geographical point, whose position is within a distance radius centered around a provided point of origin:

![Illustration of geoDistance](https://docs.kuzzle.io/geolocation/geoDistance.png)

A `geoDistance` filter contains the following properties:

* a geopoint ([accepted formats](https://github.com/kuzzleio/koncorde/wiki/API-Reference#convertgeopoint)) defining the point of origin. This geopoint attribute must be named after the geographical point to test in future documents
* a `distance` parameter ([accepted formats](https://github.com/kuzzleio/koncorde/wiki/API-Reference#convertdistance))

### Syntax

```
geoDistance: {
  <geopoint field name>: {
    <geopoint description>
  },
  distance: <geodistance>
}
```

### Example

Given the following documents:

```javascript
{
  firstName: 'Grace',
  lastName: 'Hopper',
  location: {
    lat: 32.692742,
    lon: -97.114127
  }
},
{
  firstName: 'Ada',
  lastName: 'Lovelace',
  location: {
    lat: 51.519291,
    lon: -0.149817
  }
}
```

The following filter will match the second document only:

```javascript
{
  geoDistance: {
    location: {
      lat: 51.5029017,
      lon: -0.1606903
    },
    distance: '10km'
  }
}
```

## geoDistanceRange

Filter documents containing a geographical point, whose position is within a distance range from a given point of origin:

![Illustration of geoDistanceRange](https://docs.kuzzle.io/geolocation/geoDistanceRange.png)

A `geoDistanceRange` filter contains the following properties:

* a geopoint([accepted formats](https://github.com/kuzzleio/koncorde/wiki/API-Reference#convertgeopoint)) defining the center point of the distance range. This geopoint attribute must be named after the geographical point to test in future documents
* a `from` attribute, describing the minimum distance from the center point, using a geodistance ([accepted formats](https://github.com/kuzzleio/koncorde/wiki/API-Reference#convertdistance))
* a `to` attribute, describing the maximum distance from the center point, using a geodistance ([accepted formats](https://github.com/kuzzleio/koncorde/wiki/API-Reference#convertdistance))

### Syntax

```
geoDistanceRange: {
  <geopoint field name>: {
    <geopoint description>
  },
  from: <geodistance>,
  to: <geodistance>
}
```

### Example

Given the following documents:

```javascript
{
  firstName: 'Grace',
  lastName: 'Hopper',
  location: {
    lat: 32.692742,
    lon: -97.114127
  }
},
{
  firstName: 'Ada',
  lastName: 'Lovelace',
  location: {
    lat: 51.519291,
    lon: -0.149817
  }
}
```

The following filter will match the second document only:

```javascript
{
  geoDistanceRange: {
    location: [51.5029017, -0.1606903],
    from: '1km',
    to: '10 kilometers'
  }
}
```

## geoPolygon

Filter documents containing a geographical point, confined within a polygon of an arbitrary number of sides:

![Illustration of geoPolygon](https://docs.kuzzle.io/geolocation/geoPolygon.png)

A `geoPolygon` filter is described using an array of geopoints ([accepted formats](https://github.com/kuzzleio/koncorde/wiki/API-Reference#convertgeopoint)). At least 3 points are needed.

Koncorde automatically closes geopolygons.

Different geopoint formats can be used to describe different corners of a polygon.

### Syntax

```
geoPolygon: {
  <geopoint field name>: {
    points: <geopoints array>
  }
}
```

### Example

Given the following documents:

```javascript
{
  firstName: 'Grace',
  lastName: 'Hopper',
  location: {
    lat: 32.692742,
    lon: -97.114127
  }
},
{
  firstName: 'Ada',
  lastName: 'Lovelace',
  location: {
    lat: 51.519291,
    lon: -0.149817
  }
}
```

The following filter will match the second document only:

```javascript
{
  geoPolygon: {
    location: {
      points: [
        { lat: 51.523029, lon: -0.160793 },
        [51.522842, -0.145043],
        '51.518303, -0.146116',
        { latLon: {lat: 51.516487, lon: -0.162295 }},
        'gcpvh6uxh60x1'
      ]
    }
  }
}
```

## in

Like [equals](#equals), but accepts an array of possible scalar values to be tested.

### Syntax

`in: { <field name>: <array of values> }`

### Example

Given the following documents:

```javascript
{
  firstName: 'Grace',
  lastName: 'Hopper'
},
{
  firstName: 'Ada',
  lastName: 'Lovelace'
},
{
  firstName: 'Marie',
  lastName: 'Curie'
}
```

The following filter validates the first two documents:

```javascript
{
  in: { firstName: ['Grace', 'Ada'] }
}
```

## missing

A filter matching documents either with a missing field in an object, or with a missing value in an array.

### Syntax

`missing: 'nested.field.path'`
(see [nested field syntax](https://github.com/kuzzleio/koncorde/wiki/Nested-Fields-&-Array-Values#nested-properties))

`missing: 'nested.array[value]'`
(see [array value syntax](https://github.com/kuzzleio/koncorde/wiki/Nested-Fields-&-Array-Values#array-values)

The following syntax is deprecated since Koncorde 1.2, and supported for backward compatibility only:

`missing: { field: 'nested.field.path' }`


### Example

Given the following documents:

```javascript
{
  firstName: 'Grace',
  lastName: 'Hopper',
  city: 'NYC',
  hobbies: ['compiler', 'COBOL'],
  alive: false
},
{
  firstName: 'Ada',
  lastName: 'Lovelace',
  city: 'London',
  hobbies: ['algorithm', 'programming'],
}
```

The following filter validates the second document:

```javascript
{
  missing: 'alive'
}
```

And this filter validates the first document: 

```javascript
{
  missing: 'hobbies["algorithm"]'
}
```

## range

Filters documents with number attributes within a provided interval.

A range can be defined with at least one of the following arguments:

* `gte`: Greater-than or equal to `<number>`
* `gt`: Greater-than `<number>`
* `lte`: Less-than or equal to
* `lt`: Less-than

Ranges can be either bounded or half-bounded.

### Syntax 

```
range: {
  <field to be tested>: {
    [gte]: <number>,
    [gt]: <number>,
    [lte]: <number>,
    [lt]: <number>
  }
}
```

### Example

Given the following documents:

```javascript
{
  firstName: 'Grace',
  lastName: 'Hopper',
  age: 85,
  city: 'NYC',
  hobby: 'computer'
},
{
  firstName: 'Ada',
  lastName: 'Lovelace',
  age: 36
  city: 'London',
  hobby: 'computer'
},
{
  firstName: 'Marie',
  lastName: 'Curie',
  age: 55,
  city: 'Paris',
  hobby: 'radium'
}
```

The following filter validates the last two documents:

```javascript
{
  range: {
    age: {
      lt: 85
    }
  }
}
```

## regexp

The `regexp` filter matches attributes using either [RE2](https://github.com/google/re2) (by default), or [PCREs](https://en.wikipedia.org/wiki/Perl_Compatible_Regular_Expressions).

See Koncorde's [constructor](https://github.com/kuzzleio/koncorde/wiki/API-Reference#constructor) options to know how to choose the regexp engine.

### Syntax

A `regexp` filter has the following structure, splitting the usual `/pattern/flags` into two parts:

```javascript
regexp: {
  <field name>: {
    value: '<search pattern>',
    flags: '<modifier flags>'
  }
}
```

If you don't need any modifier flag, then you may also use the following simplified form:

```javascript
  regexp: {
    <field name>: '<search pattern>'
  }
```

### Example

Given the following documents:

```javascript
{
  firstName: 'Grace',
  lastName: 'Hopper'
},
{
  firstName: 'Ada',
  lastName: 'Lovelace'
}
```

The following filter validates the first document:

```javascript
{
  regexp: {
    firstName: {
      value: '^g\w+',
      flags: 'i'
    }
  }
}
```

# Operands

Operands allow to compose complex filters. 

## and

The `and` filter takes an array of filter objects, combining them with AND operands.

### Syntax

`and: Object[]`

### Example

Given the following documents:

```javascript
{
  firstName: 'Grace',
  lastName: 'Hopper',
  city: 'NYC',
  hobby: 'computer'
},
{
  firstName: 'Ada',
  lastName: 'Lovelace',
  city: 'London',
  hobby: 'computer'
}
```

The following filter validates the first document:

```javascript
{
  and: [
    { equals: { city: 'NYC' } },
    { equals: { hobby: 'computer' } }
  ]
}
```

## bool

A filter matching documents matching boolean combinations of other queries.

This operand accepts at least one of the following attributes:

* `must`: all listed conditions must be `true`
* `must_not`: all listed conditions must be `false`
* `should`: at least one of the listed condition must be `true`
* `should_not`: at least one of the listed condition must be `false`


### Syntax

```
bool: {
  [must]: Object[],
  [must_not]: Object[],
  [should]: Object[],
  [should_not]: Object[]
}
```

### Example

Given the following documents:

```javascript
{
  firstName: 'Grace',
  lastName: 'Hopper',
  age: 85,
  city: 'NYC',
  hobby: 'computer'
},
{
  firstName: 'Ada',
  lastName: 'Lovelace',
  age: 36
  city: 'London',
  hobby: 'computer'
},
{
  firstName: 'Marie',
  lastName: 'Curie',
  age: 55,
  city: 'Paris',
  hobby: 'radium'
}
```

The following filter validates the second document:

```javascript
{
  bool: {
    must : [
      { in : { firstName : ['Grace', 'Ada'] } },
      { range: { age: { gte: 36, lt: 85 } } }
    ],
    'must_not' : [
      { equals: { city: 'NYC' } }
    ],
    should : [
      { equals : { hobby : 'computer' } },
      { exists : 'lastName' }
    ]
  }
}
```

## not

The `not` filter inverts a matching result.

### Syntax

`not: Object`

### Example

Given the following documents:

```javascript
{
  firstName: 'Grace',
  lastName: 'Hopper',
  city: 'NYC',
  hobby: 'computer'
},
{
  firstName: 'Ada',
  lastName: 'Lovelace',
  city: 'London',
  hobby: 'computer'
}
```

The following filter validates the first document:

```javascript
{
  not: { equals: { city: 'London' } }
}
```

## or

The `or` filter takes an array containing filter objects, combining them using OR operands.

### Syntax

`or: <array>`

### Example

Given the following documents:

```javascript
{
  firstName: 'Grace',
  lastName: 'Hopper',
  city: 'NYC',
  hobby: 'computer'
},
{
  firstName: 'Ada',
  lastName: 'Lovelace',
  city: 'London',
  hobby: 'computer'
},
{
  firstName: 'Marie',
  lastName: 'Curie',
  city: 'Paris',
  hobby: 'radium'
}
```

The following filter validates the first two documents:

```javascript
{
  or: [
    { equals: { city: 'NYC' } },
    { equals: { city: 'London' } }
  ]
}
```
