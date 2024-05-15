The LUTE Cookbook provides examples, source code, and links which can be used as a base for your experience or as a point to learn from.

Good luck and have fun!

# Downloading Examples
Where links have been provided, simply download these and import the packages then follow the instructions for that specific example.

# Using Built-In Examples
Some examples are provided as [[Blueprints]] so please follow instructions on how to import the specific example and then follow the instructions.

# Source Code Examples
Some examples may actually be more complex tutorials which require digging into the code for LUTE, in this case you can either copy over code or download specific files to use as a base for that specific example and tutorial.


# First Example: Simple "Find the Rock" game

To start off, let's try to create a simple game set in Avebury, where you have to go around to a few set of stones, each one of them telling you a story about it, and you having to decipher from the clues the "hidden" stone underground.

Create a new scene, and make it completely empty - we will be using one of the prefabs that contains most of the things you need to start. This prefab is located under `Assets->LUTESampleExamples->Prefabs` and is called `BasicGame`. 

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/a027b717-f1ca-4d1f-8ef3-bb8007024344)

Take that and drag it into the scene, so now your Hierarchy should look something like this

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/730ee1f8-8956-4e1c-a36d-622d4364b616)

Open up the Flow Engine window, and let's start making the game! 

We need a start node, so the engine knows where to start from. I am using one of the already predefined custom nodes, the `Start node`. Just right click anywhere within the Flow Engine, and select that.

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/8b5cbb95-2fce-4f8f-bead-2367dac1235f)

Click on the node, and the inspector should pop up on the right, like this:

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/b7d82936-eb5e-4ad2-8c12-a8fdd16fa798)

I'll rename the node for easier readability to `Start`.

Next, let's make a simple menu, so that the player can chose to either Start the game, or Quit it. To do this, create a new node by right clicking and selecting `Add New Node`. I will rename it to `Main Menu`, and add 2 `MenuChoice` orders to this node (I am using the very handy search feature to find it faster):

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/4c097335-f21f-4d18-ac94-214e1fc73861)

That order needs a target node for when the player clicks on it, so click on the first order, and point it to the `Start` node we created earlier:

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/d1300d8e-5e28-4d25-ac10-d944b81392db)

The Flow Engine window should look something like this, where the `Main Menu` has an arrow pointing to `Start`:

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/8788e233-b5e2-4376-9d0b-f8e21c5ebac8)

Don't forget to change the Text of each choice, in this case, the first button would be Start, and the second one would be Quit. We also need to create a quit Node, so that we can point the Quit button to that. I created a new node, set the Node Name to `Quit`, changed its colour to red (to make it pop out a bit more), and added a `Quit/Exit` order to it:

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/0577ac88-4328-4aa0-a767-b9a97553f131)

After you connect the Main Menu to Start and Quit, it should look like this:

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/9a48077c-9bdf-4831-85a6-e330020a8c86)

Now, to actually start adding some narrative to the game!

I want to start off with a dialogue box that introduces the player to the game, a "Tutorial", and goes through what they need to do. To do that, I create a new node, and after changing the name and description, I add a `Dialogue` order. In there, I can edit things like what the text is going to say, the typing speed, fading, etc. For now, I give a short introduction with the place and premise.

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/c4d64554-7d19-4ad1-ba56-98fc500cada9)

I can add another `Dialogue` order after this, which is going to be played after the player clicks (as you can see in the screenshot, I have ticked `Wait For Click`). This is what the second piece of dialogue looks like:

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/b69e344b-d670-4049-bf7c-1e9191584440)

Note that I selected `Fade When Done`, as I want it to go away to let the player move on. All that is left to do now is connect the `Start` node to the `Start Dialogue` node, and you can do that by going to the `Start` node, and adding a `Next Node` order:

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/9ad39cb9-f7ba-4d47-bbcd-9039f1bb6de7)

Your Flow Engine should look something like this:

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/f97570ef-2fe8-48f5-afee-f040cbddfc6f)


## Adding a location prerequisite for the start







