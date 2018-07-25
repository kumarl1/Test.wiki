1) Let and Var
No variable scoping in es6
like :- 
console.log(id);                       
let id=10;  // will throw an error.       
console.log(id)
 var id=10  // ID is undefined//  ES5

2) Block scoping in es6
 var a=10;   { var a=20 } console.log(a) //output 10    
3) Clouser problem rsolved with let keyword   
4) Arrow function 
5) Bind,call,apply (objectScope) will not work with arrow function          
6)for of loop
7) Template literal   
8) Rest and spread (...)
9) Destructuring




-------------------------------------------------*****************----------------------------------------------
-------------------------------------------------*****************------------------------------------------------------

1) Import module
2) Class
3) Extends
4) Super()/Super.supperClassFunciton
5) Static
6) Map(),Set()

-----------------------Abstract class not supported in ES6 but We can archive this---------------
class Abstract {
  constructor() {
    if (new.target === Abstract) {
      throw new TypeError("Cannot construct Abstract instances directly");
    }
  }
}

class Derived extends Abstract {
  constructor() {
    super();
    // more Derived-specific stuff here, maybe
  }
}

const a = new Abstract(); // new.target is Abstract, so it throws
const b = new Derived(); // new.target is Derived, so no error


--------------------TypeScript----------------------------------
1) Decorator Example

function simpleDecorator(userName){
return function(target){
  target.libs = userName;
}
 		
}
@simpleDecorator("amit sharma")
class decoClass{


}
console.log(decoClass.libs);

 



                              
