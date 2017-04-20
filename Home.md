Welcome to the Javascript-NaN- wiki!

[_**NaN**_](https://www.w3schools.com/jsref/jsref_nan.asp) in Javascript is the shortcut for "**Not a number**". It tells if a value is an undefined or unrepresentable number.

Testing NaN value is not easy, because

```javascript
var any = NaN;
any === any; //result is strangley false 
```

The origin for that lies in the [IEEE floating point standards](http://standards.ieee.org/findstds/standard/754-2008.html).

Javascript offers the [_**isNaN()**_](https://www.w3schools.com/jsref/jsref_isNaN.asp) function to check if a value is _**NaN**_. Nevertheless the function has its flaws. It returns a _**true**_ for some values which are not _**NaN**_ and these are e.g. _**strings**_, [_**undefined**_](https://www.w3schools.com/jsref/jsref_undefined.asp), an empty object or a not empty object.


Luckily there is a workaround for the testing by writing an own code which as an example can be found in the "**NaN.js**" file as the  _**check_if_NaN()**_ function. 


## Content

STILL IN WORK!!