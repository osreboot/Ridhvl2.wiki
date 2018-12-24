## 1. Introduction
In this wiki we'll show you the fundamentals of Ridhvl2 using Eclipse and Java 8. We're using Eclipse Neon for the images in this wiki, however other versions of Eclipse should work just fine. 

You'll need basic Java knowledge to use Ridhvl2. Anything project-specific will be explained in the necessary depth in this wiki. You should know how to use variables, if statements, loops and methods. The extent to which you choose to use custom objects, inheritance, statics, lambdas (etc.) is up to you. Ridhvl2 is designed to be beginner-friendly and only requires the basics, though more knowledge will always improve your programs.

**I.** Install [Java 8](https://www.oracle.com/technetwork/java/javase/downloads/index.html) and the latest version
 of [Eclipse](https://www.eclipse.org/downloads/). Make sure your version of Eclipse comes with EGit (generally the standard).

**II.** Choose a destination for your Eclipse workspace. This is where all your projects will be stored.

<p align="center">
<img src=https://github.com/osreboot/Ridhvl2-Wiki-Resources/blob/master/1_1_II_Workspace.PNG width="450">
</p>

**III.** Close the `Welcome` tab. Navigate in the top toolbar `Window` > `Show View` > `Other`. From the `Show View` window, choose `Git`>`Git Repositories`. You should now have a `Git Repositories` view.

<p align="center">
<img src=https://github.com/osreboot/Ridhvl2-Wiki-Resources/blob/master/1_1_III_GitRepositoriesView.PNG width="650">
</p>

I keep this view staged at the bottom of my Eclipse editor, but wherever you choose is fine.

## 2. Cloning Ridhvl2

You'll need to clone Ridhvl2 to get a local version to use in your projects. Ridhvl2 doesn't use Maven or Gradle; users simply import the Eclipse project directly from the cloned repository.

**I.** In the `Git Repositories` view, click on the button that says `Clone a Git Repository`.

**II.** In the text field labeled `URI`, paste the following link: `https://github.com/osreboot/Ridhvl2.git`. 

The `Host` and `Repository path` text fields should be automatically filled. You'll need to enter your GitHub username and password into the `Authentication` section of this window.

<p align="center">
<img src=https://github.com/osreboot/Ridhvl2-Wiki-Resources/blob/master/1_2_II_CloneSource.PNG width="450">
</p>

**III.** Click `Next` twice until you get to the `Local Destination` section. This is where you choose a directory to store your local version of Ridhvl2. Click `Browse`, choose a location outside of your Eclipse workspace and then click `Finish`.

<p align="center">
<img src=https://github.com/osreboot/Ridhvl2-Wiki-Resources/blob/master/1_2_III_RepositoryDestination.PNG width="420">
</p>

## 3. Configuring Static Imports