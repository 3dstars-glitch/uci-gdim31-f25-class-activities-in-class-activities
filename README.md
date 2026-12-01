+-# in-class-activities
## Devlogs
### W1
The camera no longers follows the cat and stays in the place where the camera was put, it does this because it is no longer has the cat game object has a parent which prevents it from following along.

https://3dstars-glitch.itch.io/w1

### W2
R,G,B are floats because in the r,g,b setting where it is a value between 1 and 0 which means they have to be able to have decimals which no other variable types can be, 

strings are not usable cause we used operators which require a math variable type. 

Bounce is a int because there is no half bounce that can be counted which does not need a decimal nor a true/false statement. 

I did not run into the error during step 4 part 2


### W3


Table #11  

1.public string GetResponse(float friendshiplv,bool knowsSecret)

2.public void LightLv(float sanityLv)

3. public bool BeatHit(float timeHit)

4.Classes are templates with the components as created items with the methods and member variables are the tweaks between each item.

5.A overflow occurs which sets all values to zero which makes it pure white.

### W4

Table #11

1.Cat and Ball need a rigid body but only the goal should have a collider trigger

2. The Game didn't work properly on the first time due to missing the constraints and the cat started flipping


### W6

Table #11

1.What member variable(s) does this class need? It needs movespeed, turnspeed, animator.

2. What method(s) does this class need? Should it be something that Unity provides (like Start(), Update(), or a collision method), or one you write? It needs a Update, Start and a Collison Method.

3.What should the method(s) do? The Update method should move it towards the goal with accurate results, and the collision method should detect whenever it touches what the game requires to end.


### W7

Finished Doc:https://docs.google.com/document/d/1iBZihNlx92b16mfK2TXGr1CYtdDQOOh7vAeKN-P9YfU/edit?usp=sharing

Assigned Category:Unity coding

Plan For Bat Class: Variables: Speed(int),Player Position,boolen chase Methods (Start,Update,Custom Based Nearby Script to print out Cheeky)


### W8

The thing wrong with step 2 was it was using position which is global and not using translate which is local to the item

### W9

I worked on the katamari and npc code to get list of the collectibles and navmesh agent to walk away from the player

### W10

Continued working on the collectible and npc code to prevent the crashing that is occuring whenever a npc contacts a collider.
<img width="1205" height="892" alt="image" src="https://github.com/user-attachments/assets/895da94c-ba9b-4f00-bcd0-2e0acf83448f" />

## Open-Source Assets
### W1
- Animals: https://assetstore.unity.com/packages/3d/characters/animals/animals-free-animated-low-poly-3d-models-260727 
- Low-poly environment: https://assetstore.unity.com/packages/3d/environments/landscapes/low-poly-simple-nature-pack-162153 
