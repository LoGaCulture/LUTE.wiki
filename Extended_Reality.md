# Built in XR features.

Currently, LUTE has a number of XR orders available for people to use. 

# Toggling XR on and off

To start off, if you want to open up the phone camera and start using XR, you will need to use the `Toggle XR` order. This automatically initialises the XR system and opens up the camera.

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/18e1306b-5499-40ce-9ef7-0f9aac617b9a)

The order itself has a toggle to enable or disable. It has two default prefabs for plane visualisation and point cloud visualisation, which you can look at and change to fit your needs. You can also chose if the plane detection only detects horizontal, vertical, or both kinds of planes.

# Image Detection and Tracking

One of the most popular uses of AR on a phone is detecting an image and tracking it - LUTE has an order built in for that. 
The `Track Image` order consists of a list of images to be detected:

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/73a684e7-f09a-4b7d-b049-7084a9f5ffad)

Once you add an image with the plus symbol, you have a number of options to fill in:
* The texture of the image you want to track;
* A name of the XR object so you can reference it in other orders;
* The physical width of the actual image, as the computer vision algorithm used needs it;
* The position the provided game object should be spawned at as an offset from the centre of the image; and
* The object you want to spawn on top of the image - this can range from a simple overlay image to a 3D object and more.

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/1bb2ae77-4770-4700-8880-0bb41c35be5f)


***!!Important information regarding the tracking image!!***

The order uses the unity `ReferenceImageLibrary` in the background, and adds the images during runtime. This could potentially lead to an instance where your image doesn't have enough features for the computer vision algorithms to work, in which case it would silently not work and you will be left wondering why. For this, ensure the images you decide to use have enough features. Google provides a list of best practices in creating image markers [here](https://developers.google.com/ar/develop/augmented-images#best_practices), and [here](https://pictarize.com/image-analyzer/) is a tool that you can use to check how unique the image you have chosen is. Keep in mind, the features detected by the webpage might not be the same as the ones by Unity, but it can be used as a guide. For example, here are two images, one bad, and one good:

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/a72047ea-cffb-4d72-a17c-7eea88b0e5cd)
![image](https://github.com/LoGaCulture/LUTE/assets/6618932/a3684adb-15dd-4ad9-beef-78c35529cb7d)

***Another very important thing***
For the script to be able to access the images during runtime, each image needs to have the `Read/Write` flag set in the Import Settings:

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/4460dba3-8a0e-40c4-8900-b6b5cc69db73)

If you have followed the two important things, you should now be able to use the order and it should track the image once detected, putting the 3D object on top of it. Keep in mind that the way the algorithm works, the more images you have, the more computation needs to be done on each frame, thus slowing down the app - don't use too many images, and test often.

# Place object on a plane

This is the simplest way to add a 3D object to the AR feed on the phone. There are a number of options to choose from:

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/0cf8158d-da50-4aa1-87f4-66a2143554c8)

* First off, the actual game object you want to place in AR;
* You have to give the object a name, so you can reference that object in other orders;
* You can specify if you want the object to specifically be put on a Horizontal or Vertical detected plane, or if you don't care which one, you can choose None;
* You can either choose for the phone to automatically place the object in the scene as soon as it detects the specified plane alignment, or if the user has to click on the screen to place it on that plane;
* Then you have 3 options, where you can select whether the user can rotate, scale, and move the object around;


# Place Object at Location

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/96689789-46d1-41c0-9ef6-87026e8b83b4)

For this, you need to have created a LocationVariable in the LUTE engine beforehand, with the specified GPS coordinates you want for the object to spawn at. You then have access to that Variable in the location row, as well as the game object you want to place, and a given name to that object for later reference.

# Interact with XR object

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/5cac0217-bdfe-4647-b57f-1f24a40efa8a)

This order waits for the user to interact with the specified XR object - if you don't provide anything else to the script, it only wait for a touch interaction, and then continues. You can provide a class that is derived from `InteractorEvent` which invokes the `onInteracted` UnityEvent when you want it. The order itself just subscribes to the event and wait for it to be invoked.

You can also add any object from the scene to the `On Interaction()` list, and it will be invoked when the InteractorEvent gets finished.

# Toggle Plane detection on and off

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/7fc4a317-ce1f-4e9a-af4f-3f9412f9ad4e)

This order basically enables and disables the plane detection and the rendering of the planes.

![image](https://github.com/LoGaCulture/LUTE/assets/6618932/3ee6c0b3-f713-4543-bc69-4f7ed0e0865d)

This is an example of how the planes look in the Unity built in XR Environment.
