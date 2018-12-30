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

