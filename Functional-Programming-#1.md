Pure and Impure Functions :

A pure function does not access value outside the function.

A pure function does not change values outside of itself
Given the same inputs, a pure function returns the same output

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

How to make it a pure function?

function playerLostImpure(lives) {
 return lives-1;
}

const copyPlayers = addPlayersImpure(name) ; // This will change players array as well. Size of both players and copyPlayers will be 3

Let's make the change to make it pure fuction 👍 

const copyPlayers = addPlayersImpure(players,'new candidate');

function addPlayersImpure(players,name){
 return players.concat(name);        // Concat return the new array and will not alter the existing player array.
}

or

function addPlayersImpure(players,name){
return [].concat(players,name);
}

or we can use ES6 too

fuction addPlayersImpure(players,name){
return [...players,name];
}

Note : All objects in Array are pass by reference.

Suppose, const players = ['rachit','shah',['abc']];  // Then i can alter the value of [abc] sub array from the copyPlayer array.

Note : Pure functions always give unique outputs.

