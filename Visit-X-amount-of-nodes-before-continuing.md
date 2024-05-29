# First example: Visit 4 out of 6 stones to unlock the end

In this example, I will be using the "FindTheStones" blueprint - a game where you have to visit at least 4 out of 6 marked stones on the map in order to unlock the last "secret" one. We have 6 different Nodes, each representing one stone:

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/0c223234-c77a-4c03-896d-a214b25f2109)

Each stone has a location - you can use the handy built in map in order to create location variables, just click on the "Show Map" button and a window will appear:

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/e3dc0c0f-83de-45aa-a410-2b78b57d6ea9)

You can then scroll around, and add a new location variable by right clicking where you want it to be:

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/c1341698-d128-46b8-8608-05ca00c3d110)

Now that we have 6 different stone locations, they can be added as a "Node Location" in each node property. For example, I have the node "Stone 5" have the location of "Stone5":

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/893822bc-070f-4c93-bafa-43d7b5dc1eed)

That will create a visual indicator with the number 4, as seen in the screenshot above

This means that when the player gets close to the node, it should activate. In this game's case, there is a dialogue and a variable (StonesVisited) is incremented for each stone behind the scenes.

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/a9871a52-09ea-45c4-8915-629f20b717e7)

In order to make it easier for us, we can group the 6 stones in a group, by selecting them all, right clicking on one of them, and clicking on "Group Nodes". This should create a group like this:

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/4b56e0d9-f1a9-4d17-b04c-5d26903c1b6e)

In order to make it so after any 4 stones it unlocks the final "secret" stone, first we need to set what the "Target Unlock Node" is in the Group inspector (by clicking on the group). After that, a few options will appear, and we care about the "Total Nodes To Complete" - select how many nodes you want the player to have completed before they can continue with the next nodes, like this:

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/3abd1bf4-4587-49d2-ace7-e1c972a778a7)

There should be a visual representation of the next node, and the number of inner nodes that need to be completed before being able to continue:


![image](https://github.com/LoGaCulture/LUTE/assets/6618932/fd851b39-19ea-4eea-be0e-f923e8ae8c5b)





