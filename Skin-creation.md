# Introduction

Since version 0.7.9, WarMUX breaks up skins into several layers allowing a greater flexibility regarding their interactions with the game, and also an easier way to improve and add different animations.

Each skin is now broken up according to the limbs that the body is made of, the clothes it can wear, and the motions it can do. Those 3 characteristics are described in a XML file specific to each character, which is described below. You'll find those XML files as well as images in folder /usr/share/game/warmux/body for Linux (may be without game/ depending on your distribution), or in folder C:\Program Files\Warmux\data for Windows. All examples are taken from Workrave skin.

# Limbs definitions and characters skeleton build.


As seen previously, each skin is broken up according to the body's limbs. An unlimited number of limbs can be made to describe a character. However, the more limbs there are, the more complex describing the animations will be. Therefore, you'd better find a good balance between animation and simplicity.

XML description for a limb:


    <sprite name="body-normal" type="body" >
      <image file="body.png"/>
      <anchor dx="12" dy="15"/>
      <attached member_type="head" frame="*" dx="10" dy="1"/>
      <attached member_type="arm-right"  frame="*" dx="5" dy="9"/>
      <attached member_type="arm-left"  frame="*" dx="11" dy="8"/>
      <attached member_type="foot-right"  frame="*" dx="9" dy="28"/>
      <attached member_type="foot-left"  frame="*" dx="18" dy="26"/>
      <attached member_type="jetpack" frame="*" dx="3" dy="13"/>
      <attached member_type="jetpack-belt" frame="*" dx="0" dy="20" />
    </sprite>
 


  *  name field: limb name
  *  type field: limb type. The value of the type is arbitrary, you can select any you want. However, you must select the same type to describe an identical part of a body. For instance, Workrave has 2 different bodies: one if alive (body-normal) and the other (body-dead); din each case, type is "body".
  *  image field: filename for the image corresponding to the limb (see §5 on how to use animations instead of single images).
  *  anchor field: defines adéfinit les coordonnées du point d'encrage sur l'image. Ce point sert de centre de rotation à ce membre (voir schéma ci-dessous), et de point d 'attache au membre supérieur.
  *  attached field: describes skin skeleton by indicating the various limb types (member_type) that can be connected to the limb being described. frame is used for animated limbs (see §5). dx and dy coordinates indicate the anchor point position for the connected limb (see the drawing below).



For instance, Workrave simplified body with only one arm would be:

    <sprite name="body-normal" type="body" >
      <image file="body.png"/>
      <anchor dx="12" dy="15"/>
      <attached member_type="arm-right"  frame="*" dx="5" dy="9"/>
    </sprite>
    <sprite name="arm-right-normal" type="arm-right" >
      <image file="arm.png"/>
      <anchor dx="2" dy="0"/>
    </sprite>
 
![Example of the simplified body](images/workrave_member.png)

  * Member weapon: one must connect to each body a limb of type weapon, indicating which limb holds the weapon


# Clothing definitions.


Clothing define which limbs to display and in which order, allowing to hide some behind others depending on their position.

XML description for a limb:

    <clothe name="normal">
      <member name="arm-left-normal"/>
      <member name="foot-left-normal"/>
      <member name="body-normal"/>
      <member name="head-normal"/>
      <member name="foot-right-normal"/>
      <member name="arm-right-normal"/>
      <member name="weapon"/>
    </clothe>
 

  *  name field: defines cloth name. WarMUX may display a particular cloth if it's available in the XML file (for instance, "helmet" cloth is displayed when anti-gravity weapon is being used (see §6 to discover the list of clothes).
  *  member field: 
  *  Body member: Each piece of clothing must contain a “body” member, as it serves as the base for displaying the skin.
  *  Weapon member: If the described garment can be used when the skin is wielding a weapon, a “weapon” member must be included in the garment. The weapon is always displayed in the foreground, so its layer number doesn’t matter (at least for now ;)

# Movement definitions.

Defining members based on a skeleton allows you to easily animate the character by simply specifying the movement performed by each member for each frame of the animation. WarMUX then handles propagating the movement of one member to all members attached to it. (For example, rotating the “body” member will rotate the skin’s torso as well as its arms, legs, and head)

XML description of a movement:
    <movement name="jump" speed="100">
      <collision_rect left="5" right="5" top="10" bottom="2" />
      <frame number="0">
         <member type="head" follow_crosshair="true"/>
         <member type="arm-left" angle="90" follow_speed="true"/> 
         <member type="arm-right" angle="90" follow_speed="true"/>
         <member type="foot-left" angle="0" follow_speed="true"/>
         <member type="foot-right" angle="0" follow_speed="true"/>
      </frame>
    </movement>

  *  name field: defines the name of the movement. Depending on the circumstances, WarMUX applies a specific movement to the player if it is available in the XML file (for example, the “jump” movement when the player jumps. See §6 for the list of supported movements)
  *  speed field: defines the duration in milliseconds of each frame of the animation
  *  collision_rect field: when calculating object movements in WarMUX, each object is treated as a rectangle. When the rectangles representing two objects touch, a collision is considered to have occurred. To ensure the collision detection rectangle matches the skin as closely as possible, the collision_rect field defines the edges to delete from the initial rectangle bound to the character (30x45 px rectangle).
  *  Frame number field: frame number
  *  Member field: type specifies the type of member to be moved. angle specifies the rotation angle relative to its initial position (not relative to the previous frame). The angle is in degrees, and members rotate clockwise.
  *  dx and dy specify displacements in pixels. Certain special options can be used to have the movement calculated by WarMUX (the calculated movements are added to the angles and displacements defined for the frame):
      * follow_speed allows the limb to follow the trajectory:
      * follow_crosshair allows the limb to follow the weapon’s crosshair. (no change if the weapon does not use a crosshair)
      * follow_direction rotates the limb 180° when the character is facing left. This parameter is primarily used with the “ninja-rope” movement to prevent the skin from ending up upside down when moved to the left.

# Defining limbs from animated sprites.

A limb can be created from an animated image using the standard WarMUX sprite definition syntax:

    <sprite name="yoyo" type="yoyo">
      <image file="yoyo.png">
         <grid pos="0,0" size="32,42" array="36,1" />
      </image>
      <anchor dx="29" dy="25"/>
      <animation speed="150" />
    </sprite>


  * Grid fields:
  * Pos fields: unused
  *  Size fields: size of an image making up the animation
  * Array fields: layout of the animation images in the file (here, yoyo.png consists of 36 images of 32x42 pixels arranged in a single row of 36 images).
  *  Animation fields: the speed option of the animation field gives the duration of each animation frame in milliseconds.

The attachment points for the limbs in the animation can be defined for all frames using the frame="*" option, or frame by frame by specifying the corresponding frame number in the frame field (not tested on a frame-by-frame basis).

# List of supported clothes and movements


| Action 	| Selected clothing 	| Selected movement |
|-----------|----|----|
| Default 	| normal 	| walk|
| Character death 	| dead 	| x|
| Character jump 	| x 	| jump|
| Explosion hitting the character 	| x 	| fly|
| Character drowning 	| x 	| drowned|
| Character landing (even after a jump) 	| x 	| soft-land|
| Hard landing 	| x 	| hard-land|
| Activate parachute weapon 	| x 	| parachute|
| Activate ninja rope weapon 	| x 	| ninja-rope|
| Anti-gravity weapon activated 	| x 	| helmet|
| Jetpack activated 	| jetpack 	| x|
| Use jetpack fuel 	| x 	| jetpack-fire (jetpack item already selected)|
| Use jetpack without consuming fuel 	| x 	| jetpack-nofire (jetpack item already selected)|
| Select jackhammer  	| weapon-airhamer 	| x|
| Select dynamite  	| weapon-dynamite 	| x|
| Select SuperTux weapon  	| weapon-tux 	| x|
| Select Gnu weapon 	| weapon-gnulauncher 	| x|
| Select bazooka 	| weapon-bazooka 	| x|
| Select automatic bazooka 	| weapon-automatic_bazooke 	| x|
| Select Riot Bomb 	| weapon-riot_bomb 	| x|
| Select Bounce Ball  	| weapon-bounce_ball 	| x|
| Select Grenade 	| weapon-grenade 	| x|
| Select Holy Grenade 	| weapon-holly_grenade (holly with 2 'l') 	| x|
| Select Cluster Bomb	| weapon-cluster_bomb 	| x|
| Select Pistol  	| weapon-gun 	| x|
| Select M-16 	| weapon-uzi 	| x|
| Select baseball bat  	| weapon-baseball 	| x|
| Select teleportation weapon 	| weapon-teleportation 	| x|
| Select jetpack 	| weapon-jetpack 	| x|
| Select suicide weapon 	| weapon-suicide 	| x|
| Select air strike  	| weapon-air_attack 	| x|
| Select mine launcher 	| weapon-minelauncher 	| x|
| Select “skip turn” weapon 	| weapon-skipturn 	| x|
| Anti-gravity weapon selection	| weapon-lowgrav 	| x|
| Ninja rope selection 	| weapon-ninjarope 	| x|
| Parachute weapon selection  	| weapon-parachute 	| x|
| Animation when the character is not playing 	| animation* (where * is a number) 	| animation* (where * is a number)|

# To develop

  *  All skins use the same eyes (2 files: background and pupil)
  *  Where to place the files?
  *  What are the files?
  *  How many lines (approx.) for the configuration file
  *  The team folder: its configuration file, its flag