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

Pure Function 👍 
function pureFunction(thing) { //This make it pure function.
return thing.id; 
}

//Modifying resource outside is having sideeffects

let lives = 3;

function playerLostImpure() {
  lives--;
}

const players = ['rachit','shah'];

function addPlayersImpure(name){
  players.push(name);
}