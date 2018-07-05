## forEach
* Iterates through an array
* Runs a callback function on each value in the array
* returns `undefined`
* forEach ALWAYS returns undefined

* We can call the parameters to the callback whatever we want!
* We do not always need all three parameters, use whichever ones you need, just remember the order is important!

## An example

`var arr = [1,2,3];`

`arr.forEach(function(value, index, array){`

    `console.log(value);`

`});`

// 1

// 2

// 3

// undefined

------------------------------------------
## How does it work?
`function forEach(array, callback){`

    `for(var i = 0; i < array.length; i++){`

        `callback(array[i], i, array);`

    `}`
`}`

* Iterates through an array
* Runs a callback function on each value in the array
* returns `undefined`

--------------------------------------------

## Using forEach in a function

`function halfValues(arr){`

    `var newArr = [];`

    `arr.forEach(function(val){`

        `newArr.push(val / 2);`

    `});`

    `return newArr;`
`}`

`halfValues([2,4,6]);` // [1,2,3]

Remember - forEach always returns undefined!

------------------------------------
## map
--------------------------------------

* Creates a new array
* Iterates through an array
* Runs a callback function for each value in the array
* Adds the result of that callback function to the new array
* Returns the new array
* map ALWAYS returns a new array of the SAME length

## An example
`var arr = [1,2,3];`

`arr.map(function(value, index, array){`

    `return value * 2;`

`});`

// [2,4,6]

--------------------------

## How does it work?

`function map(array, callback){`

    `var newArr = [];`

    `for(var i = 0; i < array.length; i++){`

        `newArr.push(callback(array[i], i, array));`

    `}`

    `return newArr;`

`}`

* Creates a new array
* Iterates through an array
* Runs a callback function for each value in the array
* Pushes result of the callback function to the new array
* Returns the new array

## Using map in a function

`function tripleValues(arr){`

    `return arr.map(function(value){`

        `return value * 3;`

    `});`

`}`

----------------------------------

`tripleValues([1,2,3]);` // [3,6,9]

`function onlyFirstName(arr){`

    `return arr.map(function(val){`

        `return val.first;`

    `});`
`}`

`onlyFirstName([{first: 'Tim', last:'Garcia'}, {first:'Matt', last: 'Lane'}]); `

// ['Tim', 'Matt]

------------------------------------------------------------
## filter
----------------------------------------------
* Creates a new array
* Iterates through an array
* Runs a callback function on each value in the array
* If the callback function returns true, that value will be added to the new array
* If the callback function returns false, that value will be ignored from the new array
* The result of the callback will ALWAYS be a boolean
