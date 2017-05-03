
1/29/17 Met with group about goals and roles. Discussed the best way of communication and how we will be meeting and moving forward.

2/3/17-2/4/17 Received new laptop and installed all necessary software on it to do project. Software including Unity, Visual Studio, Android Studio, and Slack. Also started some research on a way I can develop an app for an iPhone on a windows machine. I downloaded Intel XDK to program for iOS devices using HTML5.

2/5/17 Met with group and decided that Weston will do some catching up with Unity and we will all try to do the demo. We decided that Alan will find one of his friends to do the interview but if we find someone, we can ask them to do an interview. I also performed the tutorial and researched how node.js is being used in this project. I even researched and downloaded a demo from Intel XDK to see if the software will be useful for this project.

2/12/17
Met with group and interviewed our client Calvin Shoop. 
We will be using the Microsoft Kinect and Google Cardboard/ mobile app as the Virtual Reality to fulfill the project requirements. We decided to make a workout app that will assist in perfecting the user's form and technique. 
Decided that we will meet twice on Tuesday: During the day and at night, to work more on the design for this app.

2/14/17
Met with Alan twice and got our rough and detailed designs done. We drew the rough design and made an alternative for the main menu. We also used Mockflow to do our wireframes for the mobile virtual reality app. We also met with Calvin to see if he liked what we did. 

2/20/17
Met with Alan for an hour because I had to leave early. We watched and did a tutorial for developing a VR app in Unity. The app could not transfer from the computer to the phone because we had a bad cable. Alan had the free time later to try to correct. Later in the day Alan got the VR app to be transferred to his phone. Next we will find a way to connect the Kinect with the app so you can see yourself/frame in the app.

2/27/2017
Personally worked on getting the tutorial to work on an my iPhone through installing a Mac OS X virtual machine on my laptop. However, I found out that there is some problem with my laptop where I am not able to enable virtualization on it and will have to contact Acer to do so. However, we met and got a little further in our progression where we got the the Kinect to connect to the node.js server while in our Unity environment, but when we built the app on the Android phone, it shows a black screen. We got it to work by dragging the CardboardMain object (Camera) in the environment to create the VR effect. We used a predefined scene with Alice Manager installed to help us connect to the node.js server. Next we will have to figure out a way to get the phone app and the node.js server connected with each other. I will also need to eventually get Acer to fix my laptop problems so I can get back to being a more helpful partner. Until then, I will continue to research ways to complete our task in getting the VR app to connect to the node.js server to receive the data from the Kinect.

3/10/17 - 3/13/17
Researched and experimented ways to combine the kinect prefab and the GoogleVR prefab in one project all week. 
The VR interface is working and the kinect is detecting when people are in the playing area. 
The scene has been made using a sample scene. The scene is just a room built with cubes as walls, and a plane as a floor with an instructor on the side. 
Also implemented a warning when you have bumped into an object in the environment.
Next, we will try to implement navigation with the GoogleVR reticle instead of the kinect detecting your body. This will require the use of the GvrReticlePointer prefab found in the latest version of GoogleVR.
We will also be researching a way to attach the Cardboard camera to the head of the person's head in the unity environment.

3/14/17
Updated Google Cardboard to the newer version, Google VR. 
Replaced the Cardboard Camera with the GvrViewerMain prefab. 
Implemented the reticle by adding the GvrReticlePointer to the camera prefab.
Next, we will be researching a way to attach the Cardboard camera to the head of the person's head in the unity environment.

3/19/17
Made a main menu scene to navigate from menu/scene to menu/scene. 
Made "start" button to navigate to the gym scene.
Imported the KinectVR package.
Got the kinect to track all movemnets of the user.
Currently working on the exercise selection menu where users will be able to choose which exercise they want to do.
Still need to somehow make the GoogleVR camera (GvrViewerMain) set to the head of the avatar that represents the user.
Next, we will have the menus finished and the navigations will be functional.


3/28/2017
Got the GvrViewerMain to be at the head of the player by importing a KinectVR GameObject from a Demo that set its camera to the head of the player. 
Solved the problem of the scenes taking forever. The importing of a knew KinectVR GameObject helped this a lot. Also changed the MainMenu script to unload the script once a new scene is loaded.
Added functionality to the squatting exercise where if the player is in a certain area, there will be a message to squat and will be notified if they squatted good.
Fixed the build error that came up. It said that it was unable to merge the Android manifest. 
Fixed a crashing problem by updating Unity to 5.6 beta. This was released on March 17.
Got Kinect information to transfer to phone by creating a hotspot using my phone and connected to it on the laptop and phone. 
Next we plan to polish the squatting functionality and add more exercises. 

4/2/17
Wrote a User Manual that will allow the user to understand how to build the app on the phone and how to navigate through the app. 
Also added the back and main menu buttons to the gym scene to allow the user to either go back to the Selection Menu scene or to the Main Menu scene respectively.

4/9/17 -4/23/17
We began to work on fixing the pause menu to try and get it to properly work.
Found a strap for the cardboard so users will be able to wear the low budget cardboard device on their head.
Began to type up a manual for instructional purposes.
Going to try and make the file as small as the team can. Discovered a lot of materials and prefabs that do not need to be there.
Working on a new workout and optimizing the current one. Will try and make the next workout fully utilize the capabilities of the kinect. The workout will try and have the user do lunges.
Cross Group Testing to Beta Have begun to try and look for ways to make connecting to the server easier. Might look into having the user type it in with a vr keyboard, or get the server to display and connect from there.
Messaged the creator of Kinect vr and he recommended we have the user type the IP in.
Most keyboards have to be purchased so Alan will try to get the free one to work. We are attempting to make one.
We got the keypad to work. It connects to the server, but issues rose. The character does not transfer from scene to scene, seems to stay in the first one.
Still trying to fix the issues. Two models were added to each workout scene to show the user what to do as well as a text description.

