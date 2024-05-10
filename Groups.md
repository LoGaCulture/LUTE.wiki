Groups collect Nodes together and apply properties to all Nodes within the Group. Subgroups can be added to existing Groups and minimised, helping to organise Nodes and tie together large concepts.

# Creating and Inspecting a Group
Creating a group is a simple process:

1. Ensure you have at least 2 Nodes in your Flow Engine (see [[Nodes]] on the basics).
2. Using the drag rect (by holding left-click and dragging) select the Nodes you wish to group together.
3. Right-Click on any of the selected Nodes and select `Group Nodes`.

![groupSelect](https://github.com/LoGaCulture/LUTE/assets/9216959/4ad4c2ea-5444-47cf-84f2-5cf93b6b0d2c)

4. The Group Inspector Window will now be shown.

![groupInspector](https://github.com/LoGaCulture/LUTE/assets/9216959/13eedcd4-0bc4-4d63-9328-15f4e6ad40cc)

# Customising Group Name and Description
As with Nodes, it is important to name Groups in a unique fashion to ensure minimal confusion. Adding a short description of the Group is also useful when first creating a Group. The Group Inspector inherits from the Node Inpsector so changing the name and description is the same process as it was for Nodes:

1. Select the chosen Group you wish to change.
2. In the inspector window for the Group, update the name and description.
3. Observe changes in the Flow Engine window.

![groupInpsectorColour](https://github.com/LoGaCulture/LUTE/assets/9216959/2e33a63a-6f1c-48c6-9130-df500a0127ec)

You can also change the tint for the Group in the Inspector to make it unique amongst other Groups (as seen above).

N.B: Names are shown in drop downs for selecting in various other parts of LUTE, as such you may wish to name them using categories. Placing a '/' in a Group name will result in dropdowns collecting things into categories.

In the Group Inpsector you can also change 'Target Unlock Node' (see [[Unlocking_Nodes]]) and set a [Location](Maps_Locations) for the Group as well as set an Event Handler for the Group (see [[Nodes]]).

# Updating Nodes in a Group
One of the most powerful aspects of Groups is the ability to apply settings to all the Nodes in a given Group. This is useful for when Nodes share the same location or require the same Condition Check Order before they can execute; it is also useful for setting the Event Handler of all the Nodes in one place rather than on individual Nodes.

If you wish to apply the settings and parameters of a given Group to all the Nodes of that Group, simply: 

1. Select the Group you wish to change.
2. Select the `Update nodes in group` toggle.
3. In this section of the Group Inspector you can also remove, delete and select specific Nodes in the Group (this is also possible using context menus on the Flow Engine Window - see below).

![groupNodeUpdate](https://github.com/LoGaCulture/LUTE/assets/9216959/2bc28cc5-a426-4eba-a480-92d77066d4c8)

# Group Context Menu Items
Upon right-clicking a Group, we are offered two options:

![groupContext](https://github.com/LoGaCulture/LUTE/assets/9216959/6bb908be-f701-41fc-8048-562b4523e708)

## Ungrouping Groups
Ungrouping an entire Group will remove all of the Nodes from that Group and reset their parameters back (i.e., remove any relation they had to the Group). 

### Ungrouping Individual Nodes
Sometimes we may want to remove a Node from a specific Group, to do so:

1. Ensure you have a Group of Nodes.
2. Right-click on the Node you wish to remove from that Group:

![groupRemoveNode](https://github.com/LoGaCulture/LUTE/assets/9216959/aa803cd2-ec17-44c4-92d1-ef64839dcfe2)

3. Select 'Ungroup' and, if required, move the Node to outside of the Group area:

![groupRemovedNode](https://github.com/LoGaCulture/LUTE/assets/9216959/966e21bf-1f28-4100-8cb2-4d8c9764caad)

## Duplicating Groups

# Minimising Groups

# Adding Nodes to Exisiting Groups

# Sub-Groups
