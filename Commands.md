Jstore commands were made to mimic a key value databases api so if you've ever used one you can figure out how to use them fairly easily.

## Table of contents
* [Set](https://github.com/Naira0terminator/jstore/wiki/Commands#set)
* [Get](https://github.com/Naira0terminator/jstore/wiki/Commands#get)
* [Delete](https://github.com/Naira0terminator/jstore/wiki/Commands#delete)
* [Clear](https://github.com/Naira0terminator/jstore/wiki/Commands#clear)
* [Push](https://github.com/Naira0terminator/jstore/wiki/Commands#push)
* [pop](https://github.com/Naira0terminator/jstore/wiki/Commands#pop)

***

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
***
### Get
Gets data from a provided header and key. if no key is provided then it will get the header as a class that has most of the normal jstore commands.

#### Example
```javascript
// getting a key from a header
jstore.get('header', 'key');

// getting a header as an object.
const header = jstore.get('header');
header.set('key', 'value);

console.log(header.get('key'); // Output: value
```
***
### Delete
Deletes a key or a header of no key is provided.

#### Example
```javascript
// Deletes a key
jstore.delete('header', 'key');

// deletes a header
jstore.delete('header');
```
***
### Clear
Clears all keys from a header. works on header classes as well.

#### Example
```javascript
jstore.clear('header');

jstore.get('header').clear();
```
***
### Push & Pop
Pushes or pops a value into an array. only works if the value of a key is an array.

#### Example
```javascript
// to push
jstore.push('header', 'key', 'value to push');

// to pop
jstore.pop('header', 'key', 'value to pop');
```
***
