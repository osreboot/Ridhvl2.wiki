### ⚠️ IMPORTANT: Ridhvl2 has received major changes since this page was written! ⚠️
_Most of this information is no longer accurate with respect to Ridhvl2's `master` branch. A new setup guide will be created when time allows. In the meantime (if you absolutely must use the old configuration) you can switch to the `legacy-lwjgl2` branch._

## 0. Introduction

_The following page assumes Ridhvl2 has already been cloned and imported as a workspace project. Learn how to do that on [this page](https://github.com/osreboot/Ridhvl2/wiki/Eclipse-Workspace-Configuration)._

This section explains how to set up an Eclipse project that implements Ridhvl2 functionality. This procedure must be repeated once for every new project.

## 1. Updating Ridhvl2

It's important to check for new Ridhvl2 updates before starting a project.

**I.** Right click on the Ridhvl2 project in `Project Explorer`.

**II.** Choose `Team` > `Pull`. Make sure the `Reference` text field is set to `master` and click `Finish`.

<p align="center">
<img src=https://github.com/osreboot/Ridhvl2-Wiki-Resources/blob/master/2_2_II_Pull.PNG width="420">
</p>

**III.** Click `OK` in the dialog that opens. Your local version of Ridhvl2 is now up to date.

## 2. Creating the Project

**I.** Navigate in the top toolbar `File` > `New` > `Project`.

**II.** In the `New Project` dialog select `Java` > `Java Project` from the `Wizards` list.

**III.** Enter a name for your project and click `Finish`.

<p align="center">
<img src=https://github.com/osreboot/Ridhvl2-Wiki-Resources/blob/master/2_2_III_NewProject.PNG width="240">
</p>

At this point we've created a standard Java project. Now we need to add Ridhvl2 to the project's build path so we can use the features of Ridhvl2.

**IV.** Right click on the new project in `Project Explorer`.

**V.** Choose `Build Path` > `Configure Build Path...`.

**VI.** In the `Java Build Path` section, select the `Projects` tab at the top.

**VII.** Click `Add...`. Select `Ridhvl2` and click `OK`.

<p align="center">
<img src=https://github.com/osreboot/Ridhvl2-Wiki-Resources/blob/master/2_2_VI_Ridhvl2BuildPath.PNG width="240">
</p>

**VIII.** Ensure `Ridhvl2` now appears in the `Projects`section of the `Java Build Path` page. Click `Apply` and then `OK`.

<p align="center">
<img src=https://github.com/osreboot/Ridhvl2-Wiki-Resources/blob/master/2_2_VII_BuildPathPage.PNG width="460">
</p>

Congratulations! Your project is now set up. You're ready to begin writing code!

## 3. Writing the Main Class

Ridhvl2 is accessed through a single abstract class. You'll need to extend that class, override two timing methods and call the parent class's constructor. Everything else is handled behind the scenes by Ridhvl2.

**I.** Create a new class by right clicking the project and selecting `New` > `Class`. Enter a name for your class and click `Finish`.

_You'll need to select a_ `HvlTemplate` _to manage your program. In this example we'll use_ `HvlTemplateI` _("I" stands for "integrated") because it includes everything necessary to create a game._

**II.** Add the **extends** declaration for `HvlTemplateI` to the class header. Your code should look similar to the following (excluding imports):

```java
public class MyMainClass extends HvlTemplateI{

}
```

**III.** Create a constructor override. We don't need any arguments for this constructor override. You'll need to call the constructor of the parent class with the **super** call. Choose the parent class's constructor with only a single `HvlDisplay` argument, nothing else. You'll need to feed this **super** call a new instance of `HvlDisplay`. For this example we'll use a `HvlDisplayWindowed`. Let's supply reasonable arguments for `HvlDisplayWindowed` that describe the display for our program to use (in this case a 144Hz, 1280x720, non-resizable window titled "My Ridhvl Game Window").

Your code should look similar to the following:

```java
public class MyMainClass extends HvlTemplateI{

	public MyMainClass() {
		super(new HvlDisplayWindowed(144, 1280, 720, "My Ridhvl Game Window", false));
	}

}
```

<details><summary>More on HvlDisplay</summary>
<p>

***

For this example we chose to use a instance of `HvlDisplayWindowed`. This `HvlDisplay` creates a standard, draggable window on which graphics can be drawn. The arguments for `HvlDisplayWindowed`'s constructor are as follows:

_HvlDisplayWindowed_(`[max refresh rate]`, `[window width]`, `[window height]`, `[window title]`, `[is window resizable]`)

There are many options when it comes to choosing an `HvlDisplay` implementation. `HvlDisplayWindowed` also supports undecorated windows, and `HvlDisplayFullscreenAuto` automatically selects an appropriate fullscreen resolution supported by the user's system. In Eclipse, type `new HvlDisplay` and then press <kbd>Ctrl</kbd>+<kbd>Space</kbd> to see all available options.

***

</details>
<p>

**IV.** Insert the necessary method overrides. This is best done by hovering over the error on the class name and selecting `Add unimplemented methods`. This will create the `void initialize()` and `void update(float delta)` methods.

<details><summary>Example Code Snippet</summary>
<p>

***

Your code should look similar to the following:

```java
public class MyMainClass extends HvlTemplateI{

	public MyMainClass() {
		super(new HvlDisplayWindowed(144, 1280, 720, "My Ridhvl Game Window", false));
	}

	@Override
	public void initialize() {
		
	}

	@Override
	public void update(float delta) {
		
	}

}
```

***

</details>
<p>

**V.** Create a main method that instantiates your new class. All you need to do is call the constructor you created, i.e. `new MyMainClass();`.

<details><summary>Example Code Snippet</summary>
<p>

***

Your code should look similar to the following:

```java
public class MyMainClass extends HvlTemplateI{

	public static void main(String[] args) {
		new MyMainClass();
	}
	
	public MyMainClass() {
		super(new HvlDisplayWindowed(144, 1280, 720, "My Ridhvl Game Window", false));
	}

	@Override
	public void initialize() {
		
	}

	@Override
	public void update(float delta) {
		
	}

}
```

***

</details>
<p>

Congratulations! You've created a functioning Ridhvl2 program. You're ready to start drawing graphics!

***

## 4. Understanding the Template

With `HvlTemplateI`, Ridhvl2 handles everything behind the scenes (creating the window, prepping the graphics engine, timing program updates, etc.). `void initialize()` and `void update(float delta)` are called automatically from within the template. You don't need to call these methods.

### The Initialize Method

`initialize` is run once on program startup. This method will run when the template constructor has been called, before the first `update` method is run.

This method should be used to load textures, sounds and other resources. This method should also be used to perform variable initialization across the entire program. 

_This will effectively function as the loading screen portion of your game, and all cpu-intensive operations should be placed here._

### The Update Method

`update` is run repeatedly for the duration of the program lifespan. This method runs for the first time after `initialize` is run, and for the last time after `HvlTemplate.setExiting()` is called. The rate at which this method runs is specified by the program's `HvlDisplay`. The **float** `delta` argument is the number of seconds since the last `update` execution.

This method should be used to draw graphics, play sounds and check for user inputs. This method should also be used to update all game logic and perform all program runtime actions.

_This will effectively function as the core update loop of your game. This method should be as lightweight as possible to increase program performance._