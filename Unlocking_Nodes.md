As outlined in the [[Nodes]] section, we can link Nodes and Orders together using specific calling Orders. However, it is often found that in narrative based experiences certain 'Pages' or 'Chapters' are unlocked when certain pages or groups of pages have been read.

In light of this, we have allowed Nodes to 'Unlock' other Nodes which essentially will 'Lock' the target Node and will only allow it to execute once the 'Unlock Node' has been fully completed.

This feature can also be applied to Groups where unlocking the target Node will require a certain amount of Nodes to be completed or specific Nodes to be completed within the specific 'Unlcok Group'.

# Unlocking Nodes from Nodes

Setting a target 'Unlock Node' is simple:

1. Ensure you have a Flow Engine created, the Window open and at least two Nodes created in the Engine.
2. Select the Node you wish to be the 'Key Node' (i.e., the Node that, when completed, will unlock another Node).
3. In the Node Inpsector Window you should see a property named `Target Unlock Node` with a drop-down list:

![targetUnlockNode](https://github.com/LoGaCulture/LUTE/assets/9216959/811ced45-38ac-4bef-a53b-f58b9db29187)

4. Select the Node you wish to be unlocked from the drop-down (in this case, we only have one that we can choose from). Once selected, you will see the changes reflected on the Window where a dotted line signifies the unlocking connection and the key and padlock indicates the relationship between these two Nodes:

![targetUnlockNodeWindow](https://github.com/LoGaCulture/LUTE/assets/9216959/ae77ebcc-e8b9-43f9-b4ed-08cd70e6745c)

# Unlocking Nodes from Groups
Applying the same logic to Groups is the same process with some additional settings:

1. Ensure you have a Flow Engine and Window open with a Node and a Group created.
2. Select the Group and navigate to the `Target Unlock Node` property and select the Node you wish to unlock:

![targetUnlockGroup](https://github.com/LoGaCulture/LUTE/assets/9216959/9f58c365-b168-4c29-b72e-144957288b1c)

3. As seen in the above screenshot, there are two options added: `Set Nodes to Complete` toggle and `Total Nodes to Complete`. In our scenario we have just **1** _Nodes to complete_ set which means that upon 1 or more Nodes being completed in that Group the Target Node will be unlocked.
4. However, sometimes we desire to have certain Nodes in a group unlock another Node/Group upon their completition. We can achieve this desired behavouir by toggling the `Set Nodes to Complete` to true. When we do so, some more settings appear:

![targetUnlockGroupSpecific](https://github.com/LoGaCulture/LUTE/assets/9216959/0ae71f2e-7784-49f6-b2dc-a22e4bbc551e)

5. Here you can set the number of Nodes that are required to complete the Group and choose specific Nodes that require to be completed in the Group. In this scenario, _Page 1_ and _Page 3_ must be completed to unlock the target Node.

# Unlocking Groups
**_Remember, all of this can be applied to Groups so if a Group is chosen to be unlocked, all the Nodes in that Group will be unlocked._**