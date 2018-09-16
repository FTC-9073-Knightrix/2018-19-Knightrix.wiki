Starting a new season can often times be difficult, especially as how we tend to forget things after months of not touching them. This is especially bad with programming, as we tend to use many advanced things we may have to use again only a couple times. Due to this, we never fully remember some things and may need a refresher if it happens to come up again. Every year we also get new programmers, and due to this, it is necessary to provide a way for those new programmers to become well acquainted with the specific things used to program in the FTC world, things that may not be of knowledge to even experienced programmers who have never been a part of the program. With this wiki, we are able to avoid the complications that come with those scenarios and get a head start on the season. Have a good season 😃 👍 

***
# The Test Board
This tutorial will teach the basics for starting off the season including creating the basic programs needed for working with a test board. A test board is a device used to make sure motors, controllers, and everything else wanted to test is working without needing to have a fully built robot. With this, we are able to have the programmers begin to work before we even have a structure for the robot, and will let us adapt the things we programmed to the main robot once a prototype had been built instead of having us wait until we get a prototype robot with all electronics installed to be able to make anything. To have a successful season, we need to be ahead of schedule as much possible and this is one way we are able to have that happen.

## 1. Creating HardwareMap.java

### Background Information
The first program you want to make is the [Hardware Map](https://github.com/FTC-9073-Knightrix/2018-19-Knightrix/wiki/The-Hardware-Map). The reason for this is because the Hardware Map is the place where everything is first defined. If you were to use a program higher up in the hierarchy, sensors, motors, and other devices would need to have been defined previously to work with the [defined methods](https://github.com/FTC-9073-Knightrix/2018-19-Knightrix/wiki/The-Methods). Essentially, the Hardware Map acts as our foundation for the rest of our code we will create throughout the rest of the year.

### Creating the Hardware Map
The first step to creating the Hardware Map is to open up Android Studio. On the left pane, after clicking **1: Project**, make sure the drop down menu above the folders displayed is marked as **Android**. With this, Go to the folder `TeamCode > java > org.firstinspires.ftc.teamcode` and create the program `HardwareMap.java` through **New > Java Class** if it has not been created yet. In the dialog box that pops up, under **Modifiers** make sure **Abstract** is clicked, not **None**. Once you click **OK**, the new program should appear. Open it up by double-clicking it on the left panel if it did not open up automatically, and it prompted to add to git, accept. This lets the program be backed up to GitHub and lets the rest of the team be able to contribute to the program.

Android Studio should automatically have created the class identifier, and added the class to the package.
What you need to now do is append `extends OpMode` to the identifier like this:

> public abstract class HardwareMap extends OpMode {

By extending a program, the HardwareMap now adopts the custom things defined in the file `OpMode.java` that was made for the FTC program by FIRST, and which we need to be able to create our own programs. Doing this should also give an error about how the OpMode program isn't in the package. This can easily be resolved by clicking on the underlined part of the code and clicking the keys it tells you to press. With this, `OpMode` should now be imported and the program should be free of errors.

## 2. Creating the Methods.java programs

## 3. Creating the individual programs

## 4. Applying 