

1/29/17-Gorup met, created slack group and team page on github. Discussed future plans for projects briefly.

1/31/17- Installed Unity on personal machine and researched other software.

2/1./2017 - Researched google daydream and installed unity vr package.

2/2/2017 - Played around with Unity and did tutorials

2/4/2017 - Researched the Unity VR package

2/5/2017 - Group meet to see where we are on research and to see what else needs to be looked at. We set a deadline to have kinect vr demo done by the 2/12/2017. Weston will work on Unity research while KJ and I mainly focus on getting the Demo to work.

2/6/2017 - Got a Hello world with node.js to work, still need to use it more and test things so demo will be easy to set
 up. Also did android studio hello world, not sure how much we will need to use it and what functionalities of it we will use.

Week of the 6th: Found a client and discussed what they want to see out of kinect vr. Went over options came to a decision for a fitness app for kinectvr. Calvin agreed to be very involved in this process. 

2/13-2/19
Met with client to discuss design options and see what he would want to see. We provided our input to try and plan out th design based off of functionality of kinect and vr. Client wants a mirror to be put into the game. He wants this as another way to help him get what he wants out of the app. There is a mirror in a test scene for Unity so this is possible.

2/20-2/26
Working on creating a carboard demo environment. Will try to get kinect to also work with it. 

Successfully made a small cardboard demo, could use it to test as the project progresses. The next big step is to get the kinect working with this demo so we can use it as the controller. After this step things will begin to flow progression wise. 

2/26-3/5
Trying to figure out cardboard app connectivity to the Node js server. 
So far the kinect correctly detects motion and interacts with the client scene through node js. Had to edit some code so I could connect correctly, nothing major. 
KJ and I want to be able to get the cardboard to connect correctly. I am hoping to find a small workaround to this. 
Next report we hope to have a better demo with cardboard and connect that accurately tracks and replicates motion with the characters. 
Having problems converting building the scenes onto my phone now, so testing cannot really be done till this is fixed. Need to see if I changed anything to where it will not work now, do not think I did anything major. For now I can mess around with the kinect and make a smaller test environment with that, one that can replicate what we want to create in the end. 

3/6-3/14
Created a small prototype environment. 


This environment will be small has just enough room. May need to fix scaling however, the character models seems to move only short distances. 


The team ran into a small problem where the cardboard camera is not correlating with the kinect data and the character it mimics. More time will be spent later trying to fix this. 


Core functionalities will be more of a focus so smaller problems do not take up more time than they need to. 


Collisions and triggers with boxes works perfectly. Will evolve this to work with how each exercise should be done. 


3/15-3/21
Getting close to fixing the camera problem, turns out it was easier to fix that anticipated. 

Found a avatar that actually mocks the motions received from the node js server. 

KJ has been working on the menu and seems to have made great progress with it. Will test this with phone soon. 

Will begin working on a final prototype, will try and make it as functional as possible in this last week. 

Camera follows player but from high above. Should be a quick fix. Once camera is fixed app will be put on phones for testing the implementations. 

3/21-3/28
Trying to get the phone to connect to the nodejs server. Also getting many errors when trying to run the program now. 

Fixed the errors turns out there were unnecessary files in the assets. Getting rid of them fixed it. 

Figured out that the school's wifi was blocking the phone from connecting to Node js, will use hotspot from now on. 

The apk always crashes when run on the phone. The older cardboard version works fine, but it is not optimal. 

Found a new beta update(5.6) for unity that provided a better version of cardboard to run with Google VR. It now runs on the phone. 

KJ got the menus to work to navigate to the first workout. 

Scripts for the workout are simple for now. Allows user to squat and displays when squatting and when not based off of whether or not the player is in the trigger area. 

Going to work on improving the squat workout as it is very simple right now. Node Js might be what causes some of the issues but not 100% yet on that. 

The apk takes a few reboots sometimes to get it to receive the kinect data so that needs to be optimized as well in the future.  


3/28-4/3
KJ began to work on fixing the pause menu to try and get it to properly work. 

Found a strap for the cardboard so users will be able to wear the low budget cardboard device on their head. 

Began to type up a manual for instructional purposes. 

Going to try and make the file as small as the team can. Discovered a lot of materials and prefabs that do not need to be there. 

Working on a new workout and optimizing the current one. Will try and make the next workout fully utilize the capabilities of the kinect. The workout will try and have the user do lunges. 


Cross Group Testing to Beta
Have begun to try and look for ways to make connecting to the server easier. Might look into having the user type it in with a vr keyboard, or get the server to display and connect from there. 

Messaged the creator of Kinect vr and he recommended we have the user type the IP in. 

Most keyboards have to be purchased so Alan will try to get the free one to work. KJ is attempting to make one. 

KJ got the keyboard he made to work. It connects to the server, but issues rose. The character does not transfer from scene to scene, seems to stay in the first one.

Still trying to fix the issues. Two models were added to each workout scene to show the user what to do as well as a text description. 

Final Stage:
Still working on fixing the issue with the information being passed from page to page. 

Started working and tweaking on the last few scenes while we fix the big issue. 

Finished the scenes but need to tweak a bit more

Fixed the isssue, so we need to do the last tweaks and then we can build