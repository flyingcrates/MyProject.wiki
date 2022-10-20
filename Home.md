______________________
Journal Week #1 9/3/22
1. What have you learned from watching recent development in game & simulation development ?
I recently began learning about some of the upcoming being featured by meta. One game caught my eye because of their previous revolutionary title I'd researched previously. Stress level(VR game company) previous developed 'Boneworks' which was the first game of it's time to truly give the player the complete vr physics based experience. Using inverse kinematics and unity they were able to create a fully functional physics based body. In the game you would be able to see you virtual body and it would interact with objects and terrain within the game.

Link: https://www.youtube.com/watch?v=UzximcHLn34&ab_channel=MetaQuest

2. What have you learned on Unity ?
I learned how to add and manipulate 2d rigidbody velocities in order to move the player side to side and left to right. I also used a tutorial on youtube in order to add a 2d platformer mechanic where the player is able to jump off the wall and gain upward momentum. This mechanic also for the player to scale the wall. I was able to script hitboxes on the bottom left and right of the player to detect whether the player was on the ground or sticking to a wall. In the code I also used gizmos the display the hitboxes on the player(which was a cube) during play mode.  

3. What issues you encountered and how can we addressed them?
I've ran into a few minor issues where I forgot to the set the objects in the inspector because I'm using public and/or serializing private fields in order to see it in the inspector. This would cause the script to not work properly until the object was set. Also manipulating hit hitboxes proved tedious but no major issues there.

Journal Week #2 9/15/22
1. I learned about Unreal 5 engine's lumen. It's a lighting system that is able to render your scene in realtime and it very powerful for both game development and cinematic renders. This pushes the industry forward allowing for creator to quickly pump out works of art without the lengthy process of rendering it every time you want to see what it will look like.

Link: https://docs.unrealengine.com/5.0/en-US/lumen-global-illumination-and-reflections-in-unreal-engine/

2. I've been learning about how to use unity events and how they can make your unity projects more organized. I went through a few tutorials on youtube. I came to the conclusion it takes more time to setup initially but once setup is complete it can be applied to any object. This is very powerful if you intend on using the same or a similar event on many objects.

3. I didn't encounter any major issues this week.

Journal Week #3
1. I've been messing with and reading about Stress Level Zero's Bonelab game that was released. You are able to mod in your own character or any 3D model. In essence you can play as anyone you want. I'm currently looking into seeing how to mod the game because they have allowed anybody to use their sdk which is in Unity.

Link to modding tutorials for BoneLab SDK: https://www.youtube.com/channel/UChAddbocIBUqRB_SiR2WIxg

2. I learned about 2D tilemaps in unity using youtube and the unity api. I was able to figure out how to put a collider on a tilemap to use as the foreground of a 2D platformer level. This is useful to the creation of our game because it allows us to quickly build out new levels and change and adjust old ones just as quickly. These tilemaps can also be used as the background scenery for the level.

3. I ran into a few issues with the tile maps. I'm not sure how to effectively slice sprite sheets in order to use them as tiles. Depending on the sprite sheets it's easier or harder to get the sprites into tiles cleanly. Also I learned the hard way that you need to apply your tilemap collider before you start painting the tiles because it will not apply to tiles which have previously been placed.

Journal Week #4
1. I've been reading and learning about unity ECS (aka DOTS) which has been around but is relatively new. ECS allows developers accommodate a larger amount of gameObjects. ECS differs from monobehaviour because it uses entities instead of gameObjects. On the learn unity webpage is says "using data-oriented design (DoD), as opposed to the object-oriented approach of Unity without DOTS." 

Link: https://learn.unity.com/tutorial/what-is-dots-and-why-is-it-important#5ef9fe55edbc2a002094eff1

2.I learned how to create a moving platform in unity through scripting. I used unity's movetowards command in order to move the platform to a certain area. I created two separate gameObjects to act as start and end positions. In the code I detect whether the platform has reached the end position and once it does I change the platforms destination to the start gameObject. Then once it reaches the start the same thing happens and it begins to move towards the end position. This cycle repeats endlessly. All in all this is how I created my platform.  

3. Besides syntax errors and forgetting to set random things in the unity editor the only major issue I ran into this week was making sure the player animation for wall jumping did not trigger when the ability was not yet unlocked. The way I solved this issue was by locking the the wall jump animation logic behind an if statement that checks if the player has the ability or not.

Journal Week #5
1. Meta human is a tool that allows you to quickly create realistic humans and use them in cinematic stories or games. Using meta humans you can scan anybody and get a 3D model from it. The realism allows developers to bring their movies, games, and much more to an entirely new level. There are so many possibilities when it comes to using this tool and the best part is that it's free and a cloud tool.

Link: https://www.unrealengine.com/en-US/metahuman

2. I learned how to effectively use the onTriggerEnter function in unity. This function allows for you to detect when an object collides with another object. I learned you can detect specifically which object you collided with by using CompareTag in an if statement. By using CompareTag you can set tags in the unity editor on gameObjects and then in the script you tell which tags it should be looking out for.

3. Issues I ran into were I didn't assign the tag in the editor to the object I wanted to collider with so it wasn't working until I finally assigned the correct tag to the object. Also you need a rigidbody on at least one of the objects in order to have objects collide.

Journal Week #6
1. Mixamo isn't a new tool by any means but I think it's revolutionary for aspiring game developer who don't have dime to spare. It's a free tool that is  based on the web browser making it's accessibility very easy. The tool allows you download free textured and game ready characters. Also you can choose from a vast variety of animations and apply them to your character and immediately see them preforming the animation in your browser. Then you can download them and apply them to you game, animation, movie, or whatever you want. Mixamo also provides a auto-rigging tool for any 3D model. So you can have mixamo rig your model and then apply any animation on the site to your character.

Link to website: https://www.mixamo.com/#/

2.I learned how effectively organize my scripts by creating new classes for each function. I know there's better ways out there but this was simple for me. In order to avoid the long spaghetti code on one script for example having all you features crammed into one player script. Instead I create a new class for each feature. I can still communicate with the other scripts because I set the variables I need to access to public. 

3. Problems I ran into was getting access to other variables from other scripts. I solved this by creating a public class and accessing the script directly by assigning it in the editor manually.

Journal Week #7
1. I learned unity has their own 2D rigging system. I messed around with the rigging system a bit but was unable to make reasonable progress but I got more familiar with how it works at least. The rigging system allows for you to setup limbs and create your own animations with the rig. This makes animation much easier and can be used for pretty much any 2d side scroller. Once you have your character setup all you have to do is create animations.

Link: https://learn.unity.com/tutorial/rigging-a-sprite-with-the-2d-animation-package

2. I learned how to use unity raycasting in both 3d and 2d. Basically unity allows you shoot a invisible line from any gameObject pointing in any direction. Using layer masks in unity you're able to tell the raycast which layers it can and cannot hit. For example if I wanted a raycast to go through a wall I would exempt the wall layer and it would allow for the raycast to travel through it without colliding. Raycasts are important because they can bee used for practically anything in your game. For example my 2D enemies can use raycasts to detect whether the play is in front of them or not and whether to attack or retreat from the player.

3. I ran into issues with raycasts detecting specific gameobjects. I solved the issue by creating new layers and telling unity which layers the ray could pass through and which it could not.

Journal Week#8
1. The meta quest pro is a new virtual reality headset being developed by meta starting at a cost of $1499.99. The headset will allow for both Augmented and Virtually reality, and is targeted for industry and work environment. However is still can be used for entertainment. 

Link: https://www.oculus.com/blog/meta-quest-pro-price-release-date/
2.

3.




