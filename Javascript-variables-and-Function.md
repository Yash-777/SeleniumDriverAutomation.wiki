[**`Javascript variables and Function`**](http://stackoverflow.com/a/34995357/5081877)

**[Hoisting][1]** *is the JavaScript interpreter’s action of moving all variable and function declarations to the top of the current scope.* 

*However, only the actual declarations are hoisted. by leaving assignments where they are.*

 - variable's/Function's declared inside the page are global can access anywhere in that page.
 - variable's/Functions declared inside the function are having local scope. means they are available/accessed inside the function body (scope), they are not available outside the function body.
 

**[Variable][2]**

*Javascript is called loosely typed language. Which means Javascript variables can hold value of any [Data-Type][3]. Javascript automatically takes care of changing the variable-type based on the value/literal provided during runtime.*

```Javascript 
global_Page = 10;                                                       var global_Page;      « undefined
	« Integer literal, Number Type.       -------------------      	global_Page = 10;     « Number         
global_Page = 'Yash';                         |   Interpreted   |      	global_Page = 'Yash'; « String
	« String literal, String Type.        «       AS        «      	global_Page = true;   « Boolean 
var global_Page = true;                       |                 |      	global_Page = function (){      « function
	« Boolean Type                        -------------------             var local_functionblock;  « undefined
global_Page = function (){                                                local_functionblock = 777;k;  « Number
	var local_functionblock = 777;                                  };  
	// Assigning function as a data.
};	
```
  
**Function**
```Javascript 
function Identifier_opt ( FormalParameterList_opt ) { 
	FunctionBody | sequence of statements

	« return;  Default undefined
	« return 'some data';
}
```
   

 - functions declared inside the page are hoisted to top of the page having global access.
 - functions declared inside the function-block are hoisted to top of the block.
 - Default return value of function is '[undefined][4]', [Variable][5] declaration default value also 'undefined'

        Scope with respect to function-block global. 
        Scope with respect to page undefined | not available.

 
**Function Declaration**

```Javascript 
function globalAccess() {                                  function globalAccess() {      
}                                  -------------------     }
globalAccess();                    |                 |     function globalAccess() { « Re-Defined / overridden.
localAccess();                     «   Hoisted  As   «         function localAccess() {
function globalAccess() {          |                 |         }
	 localAccess();            -------------------         localAccess(); « function accessed with in globalAccess() only.
	 function localAccess() {                          }
	 }                                                 globalAccess();
}                                                          localAccess(); « ReferenceError as the function is not defined
```
   

**Function Expression**
```Javascript 
            10;   				« literal
	   (10);  				« Expression  		(10).toString() -> '10'
var a;                      
	a = 10;   				« Expression var          a.toString()  -> '10'
(function invoke() {                            « Expression Function
 console.log('Self Invoking');        				    (function () {
});									         }) () -> 'Self Invoking'

var f; 
    f = function () {                           « Expression var Function
	console.log('var Function');                                f ()  -> 'var Function'
    };
```

*Function assigned to variable Example:*
```Javascript 
(function selfExecuting(){
	console.log('IIFE - Immediately-Invoked Function Expression');
}());

var anonymous = function (){
	console.log('anonymous function Expression');
};

var namedExpression = function for_InternalUSE(fact){
	if(fact === 1){
		return 1;
	}

	var localExpression = function(){
		console.log('Local to the parent Function Scope');
	};
	globalExpression = function(){ 
		console.log('creates a new global variable, then assigned this function.');
	};
	
	//return; //undefined.
	return fact * for_InternalUSE( fact - 1);	
};

namedExpression();
globalExpression();


javascript interpreted as

var anonymous;
var namedExpression;
var globalExpression;

anonymous = function (){
	console.log('anonymous function Expression');
};

namedExpression = function for_InternalUSE(fact){
	var localExpression;
	
	if(fact === 1){
		return 1;
	}
	localExpression = function(){
		console.log('Local to the parent Function Scope');
	};
	globalExpression = function(){ 
		console.log('creates a new global variable, then assigned this function.');
	};
	
	return fact * for_InternalUSE( fact - 1);	 // DEFAULT UNDEFINED.
};

namedExpression(10);
globalExpression();
``` 

 [jsperf][6]




  [1]: http://www.sitepoint.com/back-to-basics-javascript-hoisting/
  [2]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types#Variables
  [3]: https://msdn.microsoft.com/en-us/library/7wkd9z69(v=vs.94).aspx
  [4]: https://javascriptweblog.wordpress.com/2010/08/16/understanding-undefined-and-preventing-referenceerrors/
  [5]: http://javascript.info/tutorial/variables-and-statements
  [6]: http://jsperf.com/yashfunctions

**Note : In browser engine this, which always refers to the global object - 'window'**

```javascript
(function(windowTab){
console.log('\n Application URL « ', windowTab.location.href); 
})(this);
==================================================================================
(function(element){
console.log('\n selfinvoking function with documnet Element as a parameter');
    element.style.color = "green";

})(document.getElementById("search")); // wiki-rightbar
==================================================================================
function myNamedFunction() {
    console.log('\n Calling in selfinvoking function');
    var myArray = ["Yash-777"];
    return myArray;
}
(function( functionReturnedValue ) {
    console.log('Function returned value : ', functionReturnedValue);
})( myNamedFunction () );
==================================================================================
(function ( f ) {
    console.log('\n selfinvoking function with function as a parameter \n« String : ', f().stringKey, '\n Function : ', f().fnctionKsy () );
})(
function functionAsParameter() {
    console.log('function as a Parameter');
	// Functional scoped value
    var stringVal = "Yash-777";
    return {
		stringKey : stringVal,
		fnctionKsy : function () {
			return 'json key function expression';
		}
	};
}
);
```

Output of the above script comes like this.
```
 Application URL «  http://stackoverflow.com/questions/406192/get-current-url-in-javascript/38199254#38199254
==================================================================================
 selfinvoking function with documnet Element as a parameter
 ==================================================================================
 Calling in selfinvoking function
 Function returned value :  ["Yash-777"]
================================================================================== 
 function as a Parameter
 function as a Parameter
 
 selfinvoking function with function as a parameter 
« String :  Yash-777 
 Function :  json key function expression
```

#### The Global Object
When a function is called without an owner object, the value of this becomes the global object.

In a web browser the global object is the browser window.

> Note that this is not a variable. It is a keyword. You cannot change the value of this.
```javascript
function thiskeyword() {
	var a = 10;
	function b() {
		for(var i = 0; i < arguments.length; i++) {
			console.log('arguments[',i,'] : ', arguments[i]);
		}
		this.a = 20;
		console.log('Global Val: ', window.a);
		console.log('Local Scope Val : ', a);
	}
	b(10, 20);
	console.log('Global Val: ', window.a);
	console.log('Local Scope Val : ', a);
	
	a = this.a = 40;
	console.log('Global Val: ', window.a);
	console.log('Local Scope Val : ', a);
}
thiskeyword();
```

#### Invoking a Function with a Function Method
In JavaScript, functions are objects. JavaScript functions have properties and methods.

call() and apply() are predefined JavaScript function methods. Both methods can be used to invoke a function,
and both methods must have the owner object as first parameter.

```javascript
function myFunction(a, b) {
    return a * b;
}
var myObjectPar = myFunction.call(myObjectPar, 10, 2);     // Will return 20

myArray = [10, 2];
var myObjectArr = myFunction.apply(myObjectArr, myArray);  // Will also return 20
```
Both methods take an owner object as the first argument. The only difference is that call() 
takes the function arguments separately, and apply() takes the function arguments in an array.

#### [Lexical scoping:](http://stackoverflow.com/questions/1047454/what-is-lexical-scope)

Variables declared outside of a function are global variables and are visible everywhere in a JavaScript program.
Variables declared inside a function have function scope and are visible only to code that appears inside that function

```javascript
var scope = "I am global"; // Global Scope Variable Declaration
var globalDec = "Global Scope - Variable Declaration";
function whatismyscope() {
   var scope = "I am just a local"; // Function Scope Variable Declaration, Declarion Hoist to top of its scope.
   console.log('Lexcal Scope : ', scope);
   globalDec = "Global Scope - Variable Assignment";
}
whatismyscope();
console.log('Global Scope : ', scope);
console.log('Variable Declaration & Assignment : ', globalDec );

Output:
Lexcal Scope :  I am just a local
Global Scope :  I am global
Variable Declaration & Assignment :  Global Scope - Variable Assignment
```
First it checks for the variable value inside the current scope, if not available searches in parent scope and so on..
If the variable value is not available on any of the scope then the value is 'undefined'.

#### [closures](https://en.wikipedia.org/wiki/Closure_(computer_programming)) (also lexical closures or function closures): closure's copies are function with preserved data.

Each closure's copies are created to a function with their own free values or references(variables that are used locally, but defined in an enclosing scope).
A closure—unlike a plain function—allows the function to access those captured variables through the closure's copies of their values or references,
even when the function is invoked outside their scope.

```javascript
function startAt(x) {
   function incrementBy(y){
	return x + y;
   }

   return incrementBy;
}
var closureCopie1 = startAt(1)
var closureCopie2 = startAt(5)


console.dir( closureCopie1 )
console.dir( closureCopie2 )

console.log('Defining values in Enclosing function scope : ', closureCopie1(5));
console.log('Defining values in Enclosing function scope : ', closureCopie2(7));
```