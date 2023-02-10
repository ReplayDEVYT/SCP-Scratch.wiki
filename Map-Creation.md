# Introduction

This is the most researched and well-known part of modding.

In the Scratch editor, you should see three sprites:

![image](https://user-images.githubusercontent.com/91987199/218115531-57a09114-de03-477c-b299-9a1faf328f51.png)
![image](https://user-images.githubusercontent.com/91987199/218115537-3bc5bc1d-6d6c-4fd0-b5c4-b2b179be3674.png)
![image](https://user-images.githubusercontent.com/91987199/218115544-172d3106-ced9-42e3-8bc5-916197b0cf90.png)

These sprites are all used for map making.

# Making a hitbox

(If you need to do the background first, go to the next section and come back.)
To start off, make a map hitbox using the costume section in "level hitbox"
There are multiple hallway templates inside.

![image](https://user-images.githubusercontent.com/91987199/218115902-41a89d4a-d04c-4f0e-951f-297093cb18c5.png)

I'm going to start off by making a level called "hcz test"
Make sure your hitbox is ONLY an outline of the rooms. There should be nothing inside or outside, but if there are decorations which don't have hitboxes, add them.

![image](https://user-images.githubusercontent.com/91987199/218116236-0d84121f-a219-4eb9-b1bc-f9667c2a9e58.png)

Make sure you know the level name for later.

# Creating the level itself
Now that you have a hitbox, make a costume in "Background" with **the same exact name as your level hitbox**, so the map engine can detect it.
For example, my level has a hitbox named "hcz test", so I will make a background with the name "hcz test"
It is very recommended that you use vector for your background.

Your background should be almost the same size and shape as your level hitbox.

# Adding the level to the game

Now, go inside of the background sprite. There should be a block of code that has variables with "Player's Current Area"
Duplicate a block with this variable, and change the = to your background and hitbox sprite name, and do the same in the level hitbox sprite (If you don't have a hitbox, make one now.)

Congrats! You just made a level.