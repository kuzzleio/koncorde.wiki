Filter identifiers are unique hashes, dependant on the following:

* filters in their [canonicalized representation](https://github.com/kuzzleio/koncorde/wiki/Technical-Documentation:-Architecture)
* a seed (see the Koncorde [constructor](https://github.com/kuzzleio/koncorde/wiki/API-Reference#constructor) documentation)
* (OPTIONAL) the index scope (see the [Indexes](https://github.com/kuzzleio/koncorde/wiki/Named-Indexes) documentation)

This means that:

* filter identifiers are stable, and they can be reusable: just provide the same random seed to each new Koncorde instance
* since filters are transformed into a canonical form before a filter identifier is calculated, equivalent yet differently written filters will produce the same identifier

**Example:**

```js
import { Koncorde } from 'koncorde';

const engine = new Koncorde();

// filter1 and filter2 are equivalent
const filterId1 = engine.register({
  and: [
    { equals: { firstname: 'Grace' } },
    { exists: { field: 'hobby' } },
  ]
});

const filterId2 = engine.register({
  not: {
    bool: {
      should_not: [
        { in: { firstname: [ 'Grace' ] } },
        { exists: { field: 'hobby' } },
      ],
    },
  },
});

// Prints:
// Are filter IDs equal: true
console.log(`Are filter IDs equal: ${filterId1 === filterId2}`);
```
