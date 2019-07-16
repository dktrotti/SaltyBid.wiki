# Overview
The purpose of this page is to outline the various interactions the player can have with their fighter
# Details
## Controls
The game is a traditional 4 button fighter. This means that there are only four buttons, and the joystick that control the fighter. The buttons are:
* Jab (**J**): A light punch
* Heavy (**H**): A stronger, slower punch
* Kick (**K**): A light, faster kick
* Roundhouse (**R**): Heavy's counterpart for kicks

The joystick is in one of 9 positions at any given time. One of the cardinal directions (**U**,**F**,**D**,**B**), one of the diagonals between them (**Uf**,**Df**,**Ub**,**Db**), or neutral (**N**). Forward (**F**) is always considered to be toward the opponent, Backwards (**B**) is always considered to be away from the opponent.
## The Buffer
The Buffer (which can also be thought of as a FIFO queue) is how strings of inputs are interpreted as more complex commands. Inputs are placed in the right side of the buffer in the order they are received. The buffer constantly scrolls its contents to the left until the are eventually deposited out the back of the queue.

Upon some stimulus (either a button press entering the buffer, or a collision between a hit and hurt box usually), a window of the buffer is checked for a pattern of inputs. If a pattern is found, then an Action (if a button was pressed) or Reaction (if a collision happened) is processed. For a list of Actions and Reactions see below.
## States
The fighter can be in one of several states that limit the actions and reactions available to them. States are entered and exited through inputs or reactions a fighter is forced to take. A list of some states is as follows:
* Standing (**S**): The default state entered by releasing the joystick
* Walking (**W**): The fighter is moving forwards or backwards. Entered by holding **F** or **B** on the joystick
* In Air (**A**): The state the fighter is in whenever their feet are not touching the ground. Entered by jumping (inputting **Ub**,**U**, or **Uf** on the joystick)
* Crouching (**C**): The fighter crouches down, shrinking their hurtbox but unable to move. Entered by holding **Db**, **D**, or **Df** on the joystick.
* Hitstun (**Hs**): The fighter is unable to move or act until the hitstun timer runs out. Entered when no Reaction is found in the buffer after being hit by an opponent's attack.
* Aerial Hitstun (**Ha**): The fighter is unable to act until they hit the ground. Entered similarly to the H state, when already in the A state, or when hit by certain moves
* Blocking (**Bo**): The fighter negates incoming damage at the cost of some Guard, unable to act until the Blocking timer runs out. Entered by triggering the Block reaction on hit (see below)
* Parrying (**P**): The fighter negates incoming damage, becomes invincible for a period, and can act immediately. Entered by triggering the Parry reaction on hit (see below)
* Guardbreak (**Gb**): The fighter is stunned for a long period, unable to act. Entered by running out of Guard while blocking
* Grappling (**G**): The fighter is holding onto their opponent and will throw them as their next action. Entered by performing a Grapple (see below)

This is not necessarily a complete list, as more states will undoubtedly be found necessary during development, but these are a starting point.

With the concepts of the buffer and states explained, there is a useful shorthand for denoting Actions and Reactions. The state, followed by a colon, then the pattern which must be found in the buffer. An example of a fireball which can be input from standing, walking, or crouching could then be denoted **S|W|C:DDfFJ**
## Hitbox Types
Each move comes with some kind of animation which produces a hitbox. These hitboxes are either Low, Mid, or High (sometimes called Overhead). The type of hitbox is what determines whether or not the attack can be Blocked by the opponent in their current state (see Blocking below for details)
# Actions
Each fighter will have their own unique set of the following actions. An action is something triggered by the player hitting a button. In the case where multiple patterns fit inputs in the buffer, the longest matched pattern will be used (eg. if we're in the **S** state and both **S:H** and **S:FDDfH** are found in the buffer, **S:FDDfH** will be processed as the action)
## Normals
Normals are the most common type of move and are inputted with a single button press. Each character has 3 sets of normals, one while standing/walking, one while crouching, and one while in the air. Using our notation that means each character must implement all of the following
* **S|W:J**
* **S|W:H**
* **S|W:K**
* **S|W:R**
* **C:J**
* **C:H**
* **C:K**
* **C:R**
* **A:J**
* **A:H**
* **A:K**
* **A:R**

It should also be noted that **S|W** normals typically have Mid hitboxes, **C** normals usually have Lo or Mid, and **A** normals typically have High or Mid hitboxes. This is more a guideline than a rule but it bears mentioning here.
## Command Normals (tilts)
Command Normals are special moves which are character specific that involve a single joystick input and a button press or two simultaneous button presses. The direction of these Command Normals can say a lot about how the fighter is intended to be played. For example a more defensive character would typically have Command Normals using **Ub**, **B**, or **Db** where an aggressive character would have ones that use **Uf**, **F**, and **Df**.

One special type of command normal is the Grapple. Grapples are special moves that ignore blocking and forcibly move the enemy. Once a Grapple successfully connects, the player will have a period of time to press either **F** or **B** on the joystick resulting in either a forward or backwards throw, putting their opponent into **Ha** while creating distance between the fighters.

Some sample Command Normals could be: **C:DbK+R**, **A:DJ**, **S|W|C:FJ+K**, etc.

To start, each character must have 3 Command Normals, at least one of which must be a Grapple 
## Specials
Specials are what really define each character. They typically consist of somewhere between 3 and 5 joystick inputs, followed by one or two button presses. Some examples of specials from Street Fighter are Ryu's Fireball and Shoryu, Guile's Sonic Boom, and Dhalsim's Yoga Fire. These will largely be left up to the Fighter team to design and implement. Go nuts ;)

To start, each fighter must have 3 Specials
## EX moves
EX moves are Specials where either both punches (**J+H**) or both kicks (**K+R**) are pressed instead of the single buttons. These consume some meter and deal more damage, but use similar or the same animations as their single button counterparts. 

Each fighter shall have an EX move for each of their Specials
## Supers
Supers are powerful moves which require a full meter to use. They typically consist of 4-8 joystick inputs and 2-3 button inputs to execute.

Each fighter shall have a single super, but the ability to purchase more supers at the shop
# Reactions
Reactions are patterns found in the buffer upon being hit by an enemy attack.
## Hitstun
This is the NULL reaction. When none of the other reactions are found in the buffer window upon being hit, the fighter is put into Hitstun (**Hs**). This state lasts a few frames during which the fighter can buffer inputs, but not act on them. A fighter is also put into **Hs** on an unsuccessful block (see below). If a fighter is the air when hit, then enter **Ha** instead.
## Blocking
Blocking is a reaction taken when the **W|C:B** or **W|C:Db** patterns are found in the buffer upon being hit. If the  **W|C:B** pattern is found then Mid and High (but not Low) hitboxes are blocked, if the **W|C:Db** pattern is found then Low and Mid (but not High) hitboxes are blocked. Blocked attacks deal no damage but instead consume Guard. Blocking also locks you into the **Bo** state for a few frames. In the **Bo** state the fighter can't act and must block any attacks that hit them (enabling "Shield Strings" from the opponent which consume a large amount of the fighters Guard). If a fighter runs out of Guard while blocking they are put into the **Gb** state and are left vulnerable for a long period.
## Parries
Parries require a quick reaction and negate an opponents attack while granting invincibility to the fighter. A parry is performed when the **S|W|C|A:NUf**, **S|W|C|A:NF**, or **S|W|C|A:NDf** patterns are found in the first few spots of the buffer, where the **Uf** variant parries High hitboxes, **F** parries Mid hiboxes, and **Df** parries Low hitboxes. An unsuccessful parry will result in the fighter being put into **Hs** or **Ha** depending on their state beginning the parry.