Pure and Impure Functions :

A pure function does not access value outside the function.

Example of impure function 

const things = [
{id:1,name:'rachit'},
{id:2,name:'shah'} ]

function impureFunction() {
 const thing = things[0]; // This is accessing value from outside. Hence, making it impure function.
 return thing.id;
}


