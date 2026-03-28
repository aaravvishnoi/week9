# COMP1151 Prac Week 6

## Objectives
1. Learn how to use the Transform component to move and rotate an object.
2. Learn how to use the Input System.
3. Learn the difference between World and Self spaces.
4. Explore how different control systems affect play.

## Contents

- [COMP1151 Prac Week](#comp1151-prac-week)
  - [Objectives](#objectives)
  - [Contents](#contents)
- [To Begin](#to-begin)
- [Goal](#goal)
- [Step 0: Getting Started](#step-0-getting-started)
- [Step 1: Directional Movement](#step-1-directional-movement)
  - [Rotating the tank](#rotating-the-tank)
  - [Binding Controls to Actions - The Actions View](#binding-controls-to-actions---the-actions-view)
  - [Remap the Keys](#remap-the-keys)
- [Step 2: Steering Control](#step-2-steering-control)
  - [Creating New Actions - Drive and Steer](#creating-new-actions---drive-and-steer)
  - [Implementing the Drive Action](#implementing-the-drive-action)
  - [Implementing the Steer Action](#implementing-the-steer-action)
  - [Debugging](#debugging)
  - [World Space and Self Space](#world-space-and-self-space)
- [Step 3: Playtest](#step-3-playtest)
- [Step 4: Directional + Steering = ???](#step-4-directional--steering--)
  - [Implement This](#implement-this)
- [Advice](#advice)
- [Assets Used](#assets-used)

# To Begin

To prepare for this week's class you will need to:
> 1. **Fork** the repository using GitHub Classroom:
>    * Log in to your [GitHub](https://github.com) account.
>    * Follow the link on iLearn to the GitHub Classroom activity for this week.
>    * Click **Accept this assignment**. 
>    * Check the email account you associated with your GitHub account. You should receive an email titled `github-classroom invited you to COMP1151-26s1/comp1151-prac-week-4-[YOUR STUDENT ID]`.
>    * Click **View Invitation**.
>    * On the following page, click **Accept Invitation**. 
> 2. **Clone** the repository to your local machine.
>    * Open **GitHub Desktop**.
>    * Select **File > Clone a Repository...**.
>    * If you are not already signed in, select **GitHub.com** and press **Sign In**. This will open your web browser.
>    * Back in GitHub Desktop, select the repository `comp1151-prac-week6-[YOUR GITHUB ID]`.
>    * Choose the directory where you want to clone the repository. If you are working on the lab computers, this should be in **C:\\Users\\*YourStudentNumber*\\Documents** (remember to avoid the network drive).
>    * You will be asked **How are you planning to use this fork?**. Select **For my own purposes** and press **Continue**. 

> **Important Note**: We will continue to work from the same repository for the next prac, so please make sure to save, commit and push to your  regularly so you don't lose your progress. It is good practice to get into the habit of committing your changes regularly.

# Goal

The goal of this exercise it to explore different control schemes for driving a tank. Picking control scheme for moving a player avatar is a significant design problem we face in every game. You need to consider:
* What controller(s) are available on the platform? e.g. a PC game is typically played with keyboard and mouse, a console game with a gamepad, a mobile game with a touchscreen. 
* What kind of movement suits the avatar and gameplay? A tank moves differently to a duck or a beachball.
* What is the mapping between the controller and the avatar movement? How 'natural' is this mapping? A top-down game will require different controls to a side-on or first-person game.
* What kinds of control schemes will the player already be familiar with in this genre?
* What control scheme will promote feelings of Competence and Autonomy in the player?

Ultimately there are no right and wrong answers, there is just what feels good and allows players to experience your game the way you want. Some games do this by making control feel seamless and immersive. Others deliberately make control feel obtuse or weird. Either way, it is something that needs careful design and ample playtesting.

# Step 0: Getting Started

Your TA should provide you with a gamepad controller for this exercise. If you don't own one already, I strongly recommend you buy a similar gamepad for working at home. An Xbox controller is ideal, but Unity should also support a variety of other twin-stick USB controllers. 

The Unity project in the repo contains the resources you will use for this, including a new Gizmo to help you explore different input schemes.

> Explore the test scene provided.
> * Open the project in Unity .
> * In the Project view, open **Scenes/Controller Test**.
> * Play this scene.
> * Make sure **Gizmos** are turned on in the Game view.

You should see three gizmos, as shown below:
![Input Gizmos](<Images/Input GIzmos.png>)

* The **green** gizmo is displaying the **Player / Jump** action. This is a **Button** action, bound to the space key and the A button on your controller.
* The **red** gizmo is displaying the **Player / Steer** action. This is an **Axis** action bound to the left and right keys and the x-axis of the left stick on the controller.
* The **blue** gizmo is displaying the **Player / Move** action. This is a **Vector2** action, bound to the arrow keys and the left stick of the game controller.

> Play with both controllers (keyboard and gamepad) and investigate:
> * How do control inputs map to different action values?
> * What range of values can each controller output?
> * What difference is this likely to make for your game?
> * What happens if you try to use both controllers at the same time?

# Step 1: Directional movement

We're going to create a number of scenes that test different kinds of movement control. This is a common first step at the beginning of a new game project. Moving a player avatar is the **core toy** of many games. It is worth spending some time to make this feel right before developing more gameplay.

> Create a new scene:
> * In the **Project** view, open the **Scenes** folder.
> * Right-click on the folder and select **Create > Scenes > Scene**. (You can also access this from the **Assets** menu.) 
> * Name the Scene `Movement Test - Directional`.
> * Double-click on the new Scene to open it.

![Creating a New Scene](<Images/New Scene.png>)

> Using the assets provided in the **Sprites/kenney_top-down-tanks/PNG** folder, set up a scene with a tank and some environment.
> * Don't worry about giving the tank a gun yet. We'll do that in a later prac.

The project already includes the directional movement script we have been using in pracs and lectures.

![Directional movement script](<Images/Directional Movement.png>)

> Add this script to your tank:
> * Select the tank in the Hierarchy.
> * In the Inspector, press **Add Component** and add a **Script Machine**.
> * In the Project view, open the **Visual Scripts** folder and locate the **DirectionalMove** script.
> * Drag this script into the **Graph** slot on tank's ScriptMachine.
> * Open script in the Script Graph view.
> * Add a new float object variable called `speed` (case-sensitive) to the blackboard.
> * Play this and adjust the `speed` variable (under **Variables** in the Inspector) until it feels appropriate.
> * Test with both keyboard and gamepad. How do the controls differ?

Let's add an Input gizmo to the tank so we can visualise the input while driving.
> * In the Project view, open **Scripts/Gizmos**.
> * Select the tank in the Hierarchy view.
> * Drag the **InputGizmo** from the Projects view into the Inspector. This is an alternative way to add new components to an object.
> * Configure the parameters of the **Input Gizmo** component:
>    * **Input Action Asset** should be set by selecting *InputSystem_Actions*.
>    * **Map Name** should be set to *Player* (case-sensitive).
>    * **Action Name** should be set to *Move* (case-sensitive).
>    * **Size** and **Color** can be set to whatever you like. 
>    * **Axis Direction** and **Space** can be ignored for now.

![Input Gizmo on the Tank](<Images/Input Gizmo on Tank.png>)

Now as you drive around, you should see the input gizmo drawn on top of your tank.
![Tank with Input Gizmo](<Images/Tank with Vector2 Gizmo.png>)

### Reminder: Save, Commit and Push

> Save your changes. Commit and push them in GitHub Desktop.

## Rotating the Tank

This kind of control looks wrong because the tank does not face in the direction it is moving. Let's fix that by rotating the tank. To do this we want to use a **Set Rotation** node (a custom node we've provided for this purpose). 

![Set Rotation node](<Images/Nodes/Set Rotation node.png>)

> Experiment with this node:
> * Open the **DirectionalMove** graph in the Graph view.
> * In the fuzzy finder, select **COMP1151 > Transform > Set Rotation**.
> * Connect the node to run after the **Translate** node.
> * Change the value of the **Angle** parameter to different positive and negative values to get a feeling for what the node does.

This node expects us to provide an angle (in degrees) but we currently have a 2D direction vector. We have to work out how to turn the vector into an angle. What is the correct angle to use? Consider the image below:

![Calculating the tank rotation](<Images/Tank angle.png>)

We want to find the angle **a** that rotates the tank's **up** direction to point in the **input** direction. We could do this with trig, but fortunately, Unity already provides a node for this purpose, the **Vector 2 Signed Angle** node:

![Signed Angle Node](<Images/Nodes/Signed Angle node.png>)

This node will calculate the angle between two vectors. It is *signed*, so a positive angle is anticlockwise and a negative angle is clockwise. 

> We can use this node to calculate the correct angle the tank should be rotated.
> * In the fuzzy finder, select **Codebase > UnityEngine > Vector2 > Signed Angle**. (Note: there are two nodes with this name. You want the first one.)
> * Connect the node activation so it runs between the **Translate** node and the **Set Rotation** node.
> * Set the **From** parameter to **(0,1)**. This is the vector that points in the **up** direction.
> * Set the **To** parameter to input value from the **Get Input** node.
> * Connect the output from **Signed Angle** to **Set Rotation**.

Your graph should now look like this:

![Directional Movement with Rotation](<Images/Directional Movement with Rotation.png>)

> Test this:
> * Play with this movement scheme with both the keyboard and game controller.
> * In the Graph view, watch how the angle value output from **Signed Angle** changes with different input values.
> * Notice what happens when you let go of the controls. Why do you think this is happening?
> * How could you fix this bug? (Hint: it would require keeping track of a state variable.)

### Reminder: Save, Commit and Push

> Save your changes. Commit and push them in GitHub Desktop.

## Binding Controls to Actions - The Actions View

An Input Action asset is a file used to keep track of input information. It maps actions (like jumping, moving, shooting, etc.) to sets of inputs (like mouse clicks, button presses and joystick movements).

In the script, we use the **Player / Move** action, which is defined on the default Input Action asset provided by Unity. 

> Take a look at the current input bindings:
> * In the Project view, open **Actions/InputSystem_Actions**.
> * This should open the **Actions** view. Find an appropriate home for this window in the layout.
 
The **Actions** view looks like this:

![Actions view](<Images/Actions View.png>)

On the left, you will see the different **Action Maps** defined. These are groups of controls for a related purpose. By default, there will be two: 
* **Player** contains standard actions for controlling a player avatar.
* **UI** contains standard actions for navigating a UI.

We will focus on the **Player** map for now. You can see it already defines a number of actions, including the **Move** action we have been using so far. 

> Check this out:
> * Select the **Move** action and press the triangle to the left of its name to show the related bindings.
> * Make sure the box in the top-left corner of the view is set to **All Control Schemes**.

It should look like this:

![The Move Action](<Images/Actions/Move.png>)

There are several things to notice here:
* On the right, you can see the Move action has type **Value / Vector2**. This means that the control returns a **Vector2** value. We need to use the corresponding Input node (**Get Input: Vector2**) when reading this action.
* The action is bound to multiple different **controls**, including the left gamepad stick, the arrow keys and the WASD keys. 
* The **WASD** control is what is called a **Composite** control, made up of separate up/down/left/right inputs. 

Compare this with the **Attack** action:
![alt text](<Images/Actions/Attack.png>)

* This action has type **Button**. This means it returns a **boolean** true/false value depending on whether it is pressed.
* The action is bound to a number of different controls, including the left mouse button, the enter key and the **West** button on the gamepad (i.e. the **X** button on an Xbox controller).

This kind of action/control mapping makes it easy to adjust the controls of our game and port it across multiple platforms without having to edit our code. The input system does the job of reading controls and mapping them to actions. From the script's point of view, we just read the value of the **Move** or **Jump** action, without worrying about what controller is being used. 

## Remap the Keys

> Let's make a new control binding for the **Move** action, using the 8/4/6/2 keys on the numpad (select another set of keys if you don't have a numpad).
> * Select **Move** and click the **+** button on the right. 
> * Select **Add Up/Down/Left/Right Composite** to add a new Composite control.
> * Rename the new composite as **Numpad**.
> * Press the arrow on the left to see the individual up/down/left/right controls.
> * Select the **Up** control.
> * On the right select **Path** and click the **Listen** button.
> * On the numpad, press the **8** key.
> * Select **Numpad 8** from the list of suggestions (see image below).
> * Repeat this process to bind the Down, Left and Right controls.
> * Press the **Save Asset** button at the top-right of the Input Actions view.

![Binding Up to Numpad 8](<Images/Actions/Move - Numpad.png>)

This has created a new mapping for the **Move** action without you needing to change your script at all. 

> * Play this to check if it works.

### Reminder: Save, Commit and Push

> Save your changes. Commit and push them in GitHub Desktop.

# Step 2: Steering control

The movement scheme we've created feels very agile. The tank can rotate and change movement directions instantaneously. This doesn't feel quite right. We would expect a tank to turn more slowly and only be able to move forwards and backwards in the direction it is facing. So, let's try to prototype that kind of movement. 

> Create a new scene and a new graph:
> * Save the scene you are working in (**File > Save** or ctrl-S).
> * In the Project view, open the **Scenes** folder. 
> * Select the **Movement Test - Directional** scene.
> * In the menu, select **Edit > Duplicate** (or press ctrl-D). This will create a copy of the Scene called **Movement Test - Directional 1**.
> * Press **F2** to rename this scene to **Movement Test - Steering**.
> * Open this scene.
> * Select the tank and in the Inspector, set the **Graph** parameter on the **Script Machine** to **None**.
> * Press **New** to create a new graph.
> * Call the graph **SteeringMovement** and save it in the **Visual Scripts** folder.

When you are prototyping, it is useful to make multiple scripts and test scenes like this so you can easily swap between different movement mechanics and see how they affect play. Don't try to do everything in one scene!

### Reminder: Save, Commit and Push

> Save your changes. Commit and push them in GitHub Desktop.

## Creating New Actions - Drive and Steer

So the next control scheme we are going to try will have separate **Drive** and **Steer** inputs:
* The **Drive** input will move the tank forwards and backwards. This will be mapped to the up/down keys and the Y-axis on the gamepad left stick.
* The **Steer** input will turn the tank left and right. This will be mapped to the left/right keys and the X-axis on the gamepad left stick.

These are both **Axis** controls. They each provide a single axis of input, rather than a complete 2D vector. They are not defined by default, however we have already created the **Steer** action to show you what it should look like:

![The Steer action](<Images/Actions/Steer.png>)

Things to notice:
* The type of the action (on the right) is **Value / Axis**. This means it returns a **float** between -1 and 1.
* The action is bound to the horizontal X-axis of the gamepad left stick.
* The action is also bound to a Composite axis using the left/right arrow keys.

> Create a Drive action to match:
> 1. Press the **+** button at the top of the **Actions** view. This creates a new action in the current action map (Player).
> 2. Rename the action to **Drive**.
> 3. In the **Action Properties** on the right, 
>    * change the **Action Type** to **Value**.
>    * change the **Control Type** to **Axis**.
> 4. One control binding is already created, but isn't set. Select this.
> 5. On the right, press **Path**.
> 6. Select **GamePad > Left Stick > Y**.
> 7. Press the **+** button on the **Drive** action to add another binding.
> 8. Select **Add Positive/Negative Binding** to create a new composite control.
> 9. Set the **Positive** and **Negative** controls to the up/down keys as you did earlier.
> 10. Press the **Save Asset** button to save your changes.

These steps are illustrated below:

![Steps 1-3](<Images/Actions/Drive - Steps 1-3.png>)

![Steps 4-6](<Images/Actions/Drive - Steps 4-6.png>)

![Steps 7-8](<Images/Actions/Drive - Steps 7-8.png>)

![Steps 9-10](<Images/Actions/Drive - Steps 9-10.png>)

## Add Gizmos

To visualise the Steer and Drive actions, we'll need to change the existing InputGizmo on the tank and add a second one.

> To do this:
> * Select the tank in the Hierarchy view.
> * In the Input Gizmo change the **Action Name** to `Steer`.
> * In the Project view open **Scripts/Gizmos**.
> * Drag the **InputGizmo** onto the tank in the Inspector to create a second InputGizmo component.
> * In this second component, set:
>     * **Input Action Asset** to `InputSystem_Actions`
>     * **Map Name** to `Player`
>     * **Action Name** to `Drive`
>     * **Axis Direction** to `Vertical`

The result should look like this:

![Tank with Axis gizmos](<Images/Tank with Axis Gizmos - World.png>)

### Reminder: Save, Commit and Push

> Save your changes. Commit and push them in GitHub Desktop.

## Implementing the Drive Action

Now we can create a new movement script that uses these actions. Let's start with the **Drive** action.

> Create a script that drives the tank backwards and forwards.
> * Edit the **SteeringMovement** script you created earlier.
> * In the fuzzy finder, select **COMP1151 > Input > Get Input Axis**.
> * Connect the node activation to the On Update node.
> * Configure the node to read the Drive action you just created, set:
>     * **Input Asset** to **InputSystem_Actions**.
>     * **Mapping** to **Player**.
>     * **Action** to **Drive**.
> * As in previous scripts, turn this input into a distance to move per frame:
>    * create a `speed` object variable, 
>    * multiply it by the input value, and 
>    * scale it using a PerSecond node. (Note that this time the value is a scalar (float) rather than a Vector 2, so you will need to choose the matching version of this node.)
> * In the fuzzy finder, select **Codebase > Unity Engine > Transform > Translate (X,Y,Z,Relative To)**. This is a slightly different version of the Translate node which allows us to input the x, y and z values separately.
> * Connect the output of the **PerSecond** node to the **Y** input.

> Test this:
> * Play the game and drive up and down using both the keyboard and the gamepad.
> * In the Graph view, notice the values output by the **Get Input** node.

### Reminder: Save, Commit and Push

> Save your changes. Commit and push them in GitHub Desktop.

## Implementing the Steer Action

Now add steering to your script. This is much the same as above, except instead of using the **Translate** node, you should use the **Rotate** node found under **COMP1151 > Transform > Rotate**. This is like the **Set Rotate** node we used above, but instead of setting the rotation to a particular angle, it adds the given amount to the objects rotation. You can use this to rotate an object at a fixed speed.

![The Rotate node](<Images/Nodes/Rotate Node.png>)

> Implement this:
> * Use a **Get Input Axis** node to read the **Steer** action.
> * Use a `rotationSpeed` parameter (object variable) to set the rotation speed.
> * Multiply these together.
> * Use a **PerSecond** node to turn this into a rotation per frame.
> * Feed this angle into the **Rotate** node to rotate the tank.
> * Play the game to test turning left and right.

### Reminder: Save, Commit and Push

> Save your changes. Commit and push them in GitHub Desktop.

## Debugging

You'll probably notice two bugs:
1. The tank turns the wrong way.
2. The Drive action does not take the steering direction into account.

You should be able to figure out and fix the first bug on your own, so I'll leave that up to you. 

The second bug is also very simple to fix, but requires a new concept that we have discussed in lectures, but not in pracs.

## World Space and Self Space

The **Translate** node has a **Relative To** parameter, set to **World** by default. This means that the movement is applied according to the world's axes, also known as **Global** space. This space sets common **right** (x) and **up** (y) directions for every object in the scene. You can think of these as the north/south and east/west axes on a map. 

Every object also has its own **Self** or **Local** space, relative to its rotation. When an object rotates, it's local **right** (x) and **up** (y) axes rotate with it. You can think of this as an object's personal frame of reference as it moves around the world.

> You can see these two sets of axes in the Scene view:
> * Select the tank object.
> * Select the **Move** tool in the toolbar.
> * At the top-left of the window select **Pivot** and **Global**. The axes shown on the tank are the **Global/World** axes. 
> * In the Inspector, rotate the tank by setting **Rotation > Z** to 45 degrees. The tank sprite will rotate, but the world axes will still point in the same direction.
 
![Global axes](<Images/Global axes.png>)
 
> * Now change the view from **Global** to **Local**.
> * The axes on the tank now show the **Self** space of the tank.
> * In the Inspector, rotate the tank and watch how the axes change with the rotation.

![alt text](<Images/Local axes.png>)

## Fix the bug

We can use this in our script to make the **Drive** action move the tank in **Self** space rather than **World** space.

> Fix the script:
> * On the **Translate** node, change the **Relative To** parameter to **Self**.
> * Play this and check that it works.

The Input Gizmos have an **Space** option to draw in either **World** or **Self** space.

> * Select the tank.
> * In the Inspector, set the **Space** parameter on both InputGizmos to **Self**.

The gizmos should now rotate with the tank:

![Tank with gizmos in Self space](<Images/Tank with Axis Gizmos - Self.png>)

### Reminder: Save, Commit and Push

> Save your changes. Commit and push them in GitHub Desktop.

# Step 3: Playtest

Play both versions of the controls, directional and steering, with both the keyboard controls and the gamepad controls. 
* Which control schemes feel better on each controller?
* Which control schemes give you the best sense of Competence and Autonomy?
* Discuss this with your classmates.

# Step 4: Directional + Steering = ???

The steering control scheme works fairly well for keyboard controls, but doesn't map to the gamepad very well. The directional control maps better to the gamepad, but removes some of the challenge of driving the tank. Is there another control scheme that would provide both?

For starters, having both **Drive** and **Steer** on the same joystick feels wrong. Instead, let's use the triggers to control forwards and backwards movement (kind of like an accelerator and brake). 

> * Remap the **Drive** action to a composite of the left and right triggers on the gamepad to move forwards and backwards. 
> * Playtesting this and see how it feels. 

Secondly let's replace the steering controls with a new script that combines the Directional and Steering modes as follows:
* The left stick is now used to select a heading for the tank (as in the Directional mode)
* The tank turns slowly to face in that direction (as in the Steering mode)

So, if the tank is facing west and the player presses the joystick in the north-east direction, then the tank will slowly rotate to the right until it is pointing in that direction.

There are two new nodes you'll need to know about to solve this problem: **Transfrom : Get Up** and **Transfrom : Get Right**.

![The Get Up and Get Right nodes](<Images/Nodes/Get Up and Get Right.png>)

These nodes tell us how an object's **Local up** and **right** axes map to **Global** coordinates. So if an object's **up** direction is pointing northeast in world coordinates, then the **Get Up** node will return (0.71, 0.71) and the **Get Right** node will return (0.71,-0.71), as illustrated below.

![Converting local up and right to global coordinates](<Images/Local to Global.png>)

## Implement This

You should be able to implement this control scheme using only nodes you have encountered in this prac and previous ones. Consider:
* How do you know when the tank should turn left or right? Draw vector diagrams to show your calculation.
* What node / set of nodes can give you this answer?
* How do you change your rotation based on the result?

### Reminder: Save, Commit and Push

We will be extending this prac in next week's class, so check the webpage for your repo to make sure you have pushed everything to your GitHub repository correctly. 

# Advice

* The separation between **actions** and **controls** provided by the Unity Input System is a useful way to make your scripts more platform independent. You can change the mappings for different devices easily without having to change your code. Embrace this!
* However, different controllers will require different control schemes. A scheme that feels natural on a keyboard may not automatically map to a gamepad, or vice versa. Designing a good control scheme takes a lot of playtesting, iteration and polish. Movement is the central toy of many games, so it pays to put effort into getting this right.
* The separation of **World** (Global) and **Self** (Local) coordinate frames is a powerful concept that can simplify otherwise complex problems. Spend some time getting comfortable with these ideas. Play with them and see where they take you.
 
# Assets Used

* [COMP1151 Custom Nodes](https://github.com/COMP1151/comp1151-custom-nodes), Malcolm Ryan, Creative Commons CC0 Universal
* [Unity Utilities](https://github.com/malcolmryan/unity-utils), Malcolm Ryan, Creative Commons CC0 Universal
* [Top Down Tanks](https://kenney.nl/assets/top-down-tanks), Kenney.NL, Createive Commons CC0
