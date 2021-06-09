Filter identifiers are unique hashes, dependant on the following:

* filters in their [canonicalized representation](https://github.com/kuzzleio/koncorde/wiki/Technical-Documentation:-Architecture)
* a seed (see the Koncorde [constructor](https://github.com/kuzzleio/koncorde/wiki/API-Reference#constructor) documentation)
* (OPTIONAL) the index scope (see the [Indexes](https://github.com/kuzzleio/koncorde/wiki/Named-Indexes) documentation)

This means that:

* filter identifiers are stable and predictable, as long that the same random seed is supplied to each new Koncorde instance
* since filters are transformed into a canonical form before a filter identifier is calculated, equivalent yet differently written filters will produce the same identifier

**Example:**

In the following example, we provide a fixed random seed. Replaying this example will always generate the same result:

```js
import { Koncorde } from 'koncorde';

const seed = Buffer.from(
  'ac1bb751a1e5b3dce4a5d58e3e5e317677f780f57f8ca27b624345808b3e0e86', 
  'hex');
const engine = new Koncorde({ seed });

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
// Filter ID 1: 9505a284900033238b609b77e575c51f, Filter ID 2: 9505a284900033238b609b77e575c51f, Equals: true
console.log(`Filter ID 1: ${filterId1}, Filter ID 2: ${filterId2}, Equals: ${filterId1 === filterId2}`);
```
