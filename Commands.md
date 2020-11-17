Jstore commands were made to mimic a key value databases api so if you've ever used one you can figure out how to use them fairly easily.

## Table of contents
[set](https://github.com/Naira0terminator/jstore/wiki/Commands#set)

### Set
sets data to a given header. the data can be anything except a nested javascript object a normal one is fine.

#### Example
```javascript
// setting a string to the key header
jstore.set('header', 'key', 'value');

// uniformly setting data using an object.
jstore.set('header', {
  key: 'value',
  bool: true,
  number: 42,
  array: ['e0', 'e1, 'e2', 'e3']
  });
```

### Get
Gets data from a provided header and key. if no key is provided then it will get the header as a class that has most of the normal jstore commands.

#### Example
```javascript
const header = jstore.get('header');
header.set('key', 'value);

console.log(header.get('key'); // Output: value
```
