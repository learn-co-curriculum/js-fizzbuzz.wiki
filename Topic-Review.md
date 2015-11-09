## Objectives

1. Writing javascript conditions

## Setup

This is a short lab - simply have the lab forked and cloned and you'll be ready to go. 

## Overview

To begin, we have the following code stubbed out - a constructor for `Dog` and some methods assigned to the prototype. 

```javascript
var fizzbuzz = function(){

};
```
First thing we need to to is to pass a number to our function.

```javascript
var fizzbuzz = function(num){

};
```

The pass the first two error message we need to write a `if-statement` that returns `Fizz` if the number is dividable by 3 and "Buzz" if the number is dividable by 5.

```javascript
var fizzbuzz = function(num){
  if (num % 3 === 0){
    return "Fizz";
  } else if(num % 5 === 0){
    return 'Buzz';
  }
};
```

The most important part is the next test in our function. Our function should now return "FizzBuzz" if the number is dividable by 3 and 5. **Note** here you should add another `if/else statement` for the `if(num % 5 === 0 && num % 3 === 0)` and make the test fail. Talk about why the test failed.

The right `if/else statement` is:

```javascript
var fizzbuzz = function(num){
  if(num % 5 === 0  && num % 3 === 0){
    return 'FizzBuzz';
  }else if(num % 3 === 0){
    return 'Fizz';
  }else if(num % 5 === 0){
    return 'Buzz';
  }
};
```

The last test is asking if the number is not dividable by 3 nor 5 then it should return the number.

The solution is:

```javascript
var fizzbuzz = function(num){
  if(num % 5 === 0  && num % 3 === 0){
    return 'FizzBuzz';
  }else if(num % 3 === 0){
    return 'Fizz';
  }else if(num % 5 === 0){
    return 'Buzz';
  }else{
    return num;
  }
};
```
All the tests are passing!
