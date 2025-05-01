This page explains how to get LUTE setup within Unity.

# Forking or Cloning the Repository
You can either use our package or simply clone/fork from our repository. The benefit of forking is faster updates and you can also help collaborate with us to extend our system further. We have created a 'simple' tutorial on using GitHub Desktop to carry out this action if you need the assistance. Please see below and let us know if you have more questions on this!

[GitHub_Tutorial-LUTE.pdf](https://github.com/user-attachments/files/18411703/GitHub_Tutorial-LUTE.pdf)

# Installing LUTE Prerequisites:
1. Install the latest version of [Unity 3D](https://unity.com/download) for your chosen platform (we currently are using Unity 6000.x and plan to build our system to be backwards compatible - currently we suggest using Unity 6000 for your own sanity).
2. Open Unity via the Unity Hub and create a new project (we suggest using the Universal Render Pipeline (URP) but any basic template works).

![URPinstall](https://github.com/LoGaCulture/LUTE/assets/9216959/f71e12dc-6a21-4437-a18e-cfdce6377fe5)

3. Allow the project to create and launch into Unity.
4. If you are going to use the .unitypackage release rather than clone/fork our repository, then please see the guidance below on how to set everything up. At this stage however, we suggest:

- Closing your Unity project.
- Copying the `manifest.json` file included in the latest release.
- Replacing the `manifest.json` in your project (found in 'Your Project/Packges) with the manifest contained within the release.
- Re-open your project and ensure the correct packages have been installed.
- You can now continue on with the next steps (see below).

# Installing LUTE from GitHub releases:
As LUTE is currently not on the Asset Store (but will be soon!) you must download the latest release from our [GitHub page](https://github.com/LoGaCulture/LUTE/releases/latest).

You can then either import the package in two ways:

1. Ensure that your Unity project is open and then open the LUTE .unitypackage file from your file explorer. This will show you the import dialogue box in your Unity project - go ahead and import all assets.
2. Import LUTE into the new project by selecting Assets > Import Package > Custom Package. Ensure you choose the latest .unitypackage file you just downloaded and import all assets when prompted.
3. Head on over to the [[Third_Party]] page to ensure you have the correct packages, layers and build settings after importing the package. **This step is critical so please do not skip it.**

# Getting Started
1. Open the Flow Engine window by selecting LoGa>Show Engine Window. This will be where all your creations take place!
2. You should 'dock' the window for sake of clarity and convenience. Much like the other editor windows are docked, we reccomend docking it alongside the 'Console' window.

![windowDocked](https://github.com/LoGaCulture/LUTE/assets/9216959/ff65628d-ff81-4fa5-8f56-8e670ad4dbd7)

3. In the project window, navigate to the examples folder and open the 'Demo' scene (LUTESampleExamples>Scenes>LUTEGames>Demo).
4. Play the game with the window open.

You can observe the tool window in real time whilst the game is playing... Have a look around and watch how the game is controlled using the Flow Engine. Try the other examples and have fun getting to know LUTE!

# Upgrading?
If you want to upgrade to the latest release or reinstall then:

1. Make a backup of your project if not using version control **(Please)**.
2. Update your Unity version if required.
3. Remove LUTE and examples from project if required.
4. Download and import latest version of LUTE.
5. Copy back your original project files if required.

Any troubles with updating then please let the team know on Discord/Issue Tracker.

# System Requirements
- We recommend installing the latest version of [Unity].
- LUTE requires at least Unity 5.0 and is not compatible with Unity 4.x or earlier.
- LUTE works with both the PC & Mac versions of Unity
- LUTE builds to all known mobile platforms
- Official Unity list of [system requirements].

[Unity]: http://unity3D.com/get-unity
[system requirements]: http://unity3d.com/unity/system-requirements