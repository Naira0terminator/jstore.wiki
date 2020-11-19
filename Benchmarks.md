### all tests done on node version 14.
File size: 500 lines
```javascript
jstore.set() // average 3ms

jstore.get() // average 0.5ms

jstore.headers // average 2ms

jstore.incr() // average 3ms
```

File size: 50k lines
```javascript
jstore.set() // average 130ms

jstore.get() // average 9ms

jstore.headers // average 100ms

jstore.incr() // average 135ms
```
***
Obviously speed entirely depends on the number of lines the file has but it is still fairly fast on even a massive file. ofc a file with 50k lines is unrealistic for its use case.

if you would like to run these tests yourself you can use the tests.js file in the test folder. your results may vary depending on your system.

an additional note is that most actions that only get data or check the integrity of data on a single header will be much faster then setting data due to the fact it will only parse the given header rather then the whole file saving a lot of time.