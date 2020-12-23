# ex2

## the class ex2 made to run the pokemon's game that given in game service

### there is the lit of the function we wrote:
 - the main function creates a thread and call the function run
 - the function run create JFrame that asks for id, and the wanted game level. using this data it calls the given game service  to start the game.
 then it calls init function. since then every 10th of a second it calls the function nextNode untill the game is over.
 - the function init chooses for every agent a pokemon and locate it in the closet node. uses closestPoc function.
 - the function closestPoc find the closest pokemon to an agent. returns the edge that the pokemon is on by using ex2.updateEdge function.
 - the function updateEdge uses some functions from the arena to find the pokemon's edge.
 - the function nextNode decide where the given agent should go at the moment. if the agent has no pokemon(because it has eaten) it find the closest pokemon that that hasn't taken by another agent by using closestPoc function.