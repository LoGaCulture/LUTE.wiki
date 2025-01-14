# Launch Your LUTE Experience
Follow these quick steps to get started with LUTE. Once you're up and running, delve deeper into LUTE's capabilities and explore the documentation available.

# The Engine Window
All of the creation takes place within the Flow Engine Window and you can see your game executing through each component inside this window. We suggest opening the window and keeping it docked initially:

1. Open the window by selecting the item from the top context drop-down menus: `LUTE>Show Engine Menu`

![showEngineWindow](https://github.com/user-attachments/assets/5e01f289-1a76-4a04-b97f-d73707edf5ba)

2. Drag-and drop the window to the location you wish to dock it:

![windowDocked](https://github.com/user-attachments/assets/60536c8a-ff85-4634-b9b1-5303724293d4)

# Examples
When importing the LUTE plugin, a folder containing some examples is also included. Such examples showcase some of the core features of the system. 

To get started, we suggest checking out the 'Basic Game' and 'Demo' scenes (Assets/LUTE_Starter_Scenes/Scenes/Games). These scenes offers you a base template to work from which includes all required prefabs to use all orders in LUTE. You can use this base template to load a main and pause menu to navigate your first scene. You can also checkout the 'Level Select' scene to navigate to any of our example scenes using a graphical menu!

When loading examples, one should consider having the Flow Engine window open to immediately show how each example scene is constructed in the Flow Engine. Users can then enter play mode and watch each node and orde being executed as the game is played through.

# Creating your first scene

Creating a new scene in Unity for your first game is rather simple.

1. Choose ```File | New Scene```
2. Note: if you have any unsaved changes for the current scene you need to either save or abandon them before a new scene can be created.

3. You should now have a new scene, with a Hierarchy containing just one gameObject, a Main Camera. The new scene will have been give the default name "Untitled", which you can see in the title of the Application window.

4. Good practice is to save your scene (in the right place, with the right name), before creating your work in the scene. You should save most of your scenes in the root of your project "Assets" folder. To save your scene first choose menu: ```File | Save Scene As...```

5. Choose the location and name (we'll choose folders "Assets" and scene name "demo1"):

6. Once you have successfully saved the scene you should now see the new scene file "demo1" in your Assets folder in the Project window, and you should also see in the Application window title that you are currently editing the scene named "demo1".

# Menu: LUTE > Create
The LUTE>Create submenu offers the following items:

![createEngineWindow](https://github.com/user-attachments/assets/c5229b4a-bde0-492e-acad-122e46cd8933)

1. Create an empty engine
2. Create an engine with blueprint or add a blueprint to an exisiting engine

# Creating your first Flow Engine
To create a LUTE Flow Engine: 

1. Select `LUTE>Create>Engine`
2. A new 'BasicFlowEngine' Game Object should appear in the hierarchy window.
3. If the Flow Engine window was not open or created, this will be shown.
4. If the new Flow Engine Game Object is not selected then please select this and you will see the Flow Engine properties in the Inspector Window and the properties on the Flow Engine window:

![emptyEngine](https://github.com/user-attachments/assets/1935966e-5384-48c9-a685-ec176aca0732)

5. As visible, when a new Engine is created a single command Node is created named 'Node' which has the `Game Started` Event Handler attached (meaning it will start when the game enters **Play Mode**).

The engine has a few properties you can adjust in the inspector. These are all related to the visuals of the engine and window besides from the `Demo Map Mode` boolean check. This switches between using a dummy location on the map or the real device location (useful for testing location experiences in the editor).

# Node Properties
Clicking on a a node in the engine window will show the inspector for it. Here, we can change some basic values of the node and begin to add `orders` to begin building out your experience. To begin, change the node's name, description and tint. You should see these update in the window as well. A node's description is visible when hovering over it (and this behaviour can be toggled on/off in the engine).

1. Create a new LoGa Engine and then click the basic starting node
2. When shown the inspector for the node, update its name, description and colour (tint)

![starterNode](https://github.com/user-attachments/assets/7ba2c962-62a7-4576-8d77-f00ce25b3293)

# Adding Orders
Adding some basic mechanics to your first game is straightforward. In essence, `nodes `drive the experiences and `orders `are the individual mechanics and components that a node will iterate through when called. The basic structure is: _Engine>Node>Orders_.

A common trope you will find in narrative games is dialogue and dialogue boxes. Let's try adding this to our experience now:

1. Using your new Flow Engine window, select the starter node.
2. Click on the 'Plus' icon to show the order menu. This menu contains all possible orders that you can add to nodes (developers can add more orders with ease - see [page on custom orders]. You can search this menu for easier navigation.
3. Choose `Narrative>Dialogue`:

![dialogueBox](https://github.com/user-attachments/assets/16136fef-cabd-416f-88c0-7ec74f12c65c)

4. In the inspector window you should see more details to add information about your dialogue order:

![dialogueEditor](https://github.com/user-attachments/assets/86526449-91c2-4e95-91eb-f400529c810d)

5. You can add text, change characters and more but for now we will add a simple piece of text.
6. Run the scene and LUTE will create a dialogue window and write the text that was inputted.

![dialogueExample](https://github.com/user-attachments/assets/b546fb13-0fb7-45be-919d-48bcc6d1ee60)

You have just created your first experience using the LUTE authoring tool! Checkout further tutorials for more detailed stuff!

# Build Issues
If you are building your game to mobile (Android or iOS) you may find some errors during your build process (rather typical with Unity development). However, there may be one issue that you face which is related to some deprecated code found in Mapbox. The issue relates to gradle properties and may look like this:

![buildFail](https://github.com/user-attachments/assets/253f4c1c-772f-4c48-8553-6182ed7890fc)

If you recieve this error, we have a temporary fix:

1. Navigate to: `Library\Bee\Android\Prj\IL2CPP\Gradle` and open the `gradle.properties` with your chosen text editor.
2. Add the following line to the end of the file: `android.jetifier.ignorelist=support-v4-25.1.0`.
3. Try rebuilding with *hopefully* no errors!
4. Please contact us or report an issue if you find yourself stuck with building using LUTE!