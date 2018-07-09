1) Let and Var
No variable scoping in es6
like :- 
console.log(id);                       
let id=10;  // will throw an error.       
console.log(id)
 var id=10  // ID is undefined//  ES5

2) Block scoping in es6
 var a=10;   { var a=20 } console.log(a) //output 10                                                      
