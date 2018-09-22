Starting a new season can often times be difficult, especially as how we tend to forget things after months of not touching them. This is especially bad with programming, as we tend to use many advanced things we may have to use again only a couple times. Due to this, we never fully remember some things and may need a refresher if it happens to come up again. Every year we also get new programmers, and due to this, it is necessary to provide a way for those new programmers to become well acquainted with the specific things used to program in the FTC world, things that may not be of knowledge to even experienced programmers who have never been a part of the program. With this wiki, we are able to avoid the complications that come with those scenarios and get a head start on the season. Have a good season 😃 👍 

***
# The Test Board
This tutorial will teach the basics for starting off the season including creating the basic programs needed for working with a test board. A test board is a device used to make sure motors, controllers, and everything else wanted to test is working without needing to have a fully built robot. With this, we are able to have the programmers begin to work before we even have a structure for the robot, and will let us adapt the things we programmed to the main robot once a prototype had been built instead of having us wait until we get a prototype robot with all electronics installed to be able to make anything. To have a successful season, we need to be ahead of schedule as much possible and this is one way we are able to have that happen.

## 1. Creating HardwareMap.java

### Background Information
The first program you want to make is the [Hardware Map](https://github.com/FTC-9073-Knightrix/2018-19-Knightrix/wiki/The-Hardware-Map). The reason for this is because the Hardware Map is the place where everything is first defined. If you were to use a program higher up in the hierarchy, sensors, motors, and other devices would need to have been defined previously to work with the [defined methods](https://github.com/FTC-9073-Knightrix/2018-19-Knightrix/wiki/The-Methods). Essentially, the Hardware Map acts as our foundation for the rest of our code we will create throughout the rest of the year.

### Creating the Hardware Map
The first step to creating the Hardware Map is to open up Android Studio. On the left pane, after clicking **1: Project**, make sure the drop down menu above the folders displayed is marked as **Android**. With this, Go to the folder `TeamCode > java > org.firstinspires.ftc.teamcode` and create the program `HardwareMap.java` through **New > Java Class** if it has not been created yet. In the dialog box that pops up, under **Modifiers** make sure **Abstract** is clicked, not **None**. Once you click **OK**, the new program should appear. Open it up by double-clicking it on the left panel if it did not open up automatically, and it prompted to add to git, accept. This lets the program be backed up to GitHub and lets the rest of the team be able to contribute to the program.

Android Studio should automatically have created the class declaration, and added the class to the package.
What you need to now do is append `extends OpMode` to the declaration like this:

```java
public abstract class HardwareMap extends OpMode {
```

By extending a program, the HardwareMap now adopts the custom things defined in the file `OpMode.java` that was made for the FTC program by FIRST, and which we need to be able to create our own programs. Doing this should also give an error about how the OpMode program isn't in the package. This can easily be resolved by clicking on the underlined part of the code and clicking the keys it tells you to press. With this, **OpMode** should now be imported and the program should be free of errors.

You now only have one more thing left to do. When creating future programs, because they are relying on `HardwareMap.java` as their base, need something called the `init()` and `init_loop()` methods. These are methods requested by the `OpMode.java` program we extended to be able to run the programs we create properly on the phones. We will go more into these later, but for now, import them by typing in `public void init()` and `public void init_loop()` into the actual body of the program (check this next block of code if you have difficulty...)

`HardwareMap.java` should now look like this:

```java
package org.firstinspires.ftc.teamcode;

import com.qualcomm.robotcore.eventloop.opmode.OpMode;

public abstract class HardwareMap extends OpMode {
     public void init() {

     }

     public void init_loop() {

     }
}
```

## 2. Creating the Methods.java programs

### Background Information
The second stage of our hierarchy is the two `Methods.java` programs. These programs, as further detailed in [the Methods page](https://github.com/FTC-9073-Knightrix/2018-19-Knightrix/wiki/The-Methods), allow us to create blocks of code that we can use repeatedly without a loss of cleanliness in our code or space. By creating two programs, one for Autonomous and the other for TeleOp, we are able to create a way for the programs to run faster and have the development be less confusing for us later in the year when the amount of methods may accumulate. Dividing them up between Autonomous and TeleOp makes them easier for us to distinguish.

### Creating the Autonomous Method program
First, what we want to do is create folders to divide the Autonomous and TeleOp programs. We are going to leave `HardwareMap.java` out of these folders as we are going to be using it for both the Autonomous and TeleOp, so it doesn't need to go in one or the other but can just stay out of the folders entirely. To create the Autonomous folder, right click on the `org.firstinspires.ftc.teamcode` directory and click **New > Package**. Type in *Autonomous* and press OK. Now right click on the folder. As we did with `HardwareMap.java`, we want to create a new program with **New > Java Class**. Call it `AutoMethods.java`, make sure you enable **Modifiers > Abstract**, click OK, and when it asks to add the file to Git, press **Yes**.

Again, as we did with `HardwareMap.java`, we want to **extend** a program. But this time, we are going to be extending `HardwareMap.java`. To do this, just type in **extends HardwareMap**.

```java
public class AutoMethods extends HardwareMap {
```

As HardwareMap is in a different folder, or package, you need to click on the text that is giving the error, or the text **HardwareMap**, and follow the directions to import the program. Make sure you specifically import the program marked as being part of **TeamCode**, as that is the `HardwareMap.java` we just created prior to this.

The program should now look like this:

```java
package org.firstinspires.ftc.teamcode.Autonomous;

import org.firstinspires.ftc.teamcode.HardwareMap;

public abstract class AutoMethods extends HardwareMap {

}
```

If this turned out okay, then you are free to repeat step 2, but for the TeleOp programs. Call the new folder `TeleOp` and within it create the `TeleOpMethods.java` program. Once you finish with that, advance to the next step.

## 3. Creating the individual programs

### Background Information
The rest of the programs we will be making throughout the rest of the year are going to align closely to the programs we are about to create here. There are a few differences between the lower and higher programs in the program hierarchy. Some of those include:

- These programs do not have the **Abstract** modifier. The reason for this is that the **Abstract** modifier lets the higher up programs rely on them, and as these programs we are going to create are already the highest program in the hierarchy, there is no reason for us to have to make them like that.
- These programs will have a special identifier above the class declaration that will make the program available as an option to choose when selecting the programs to run on the screen of the Driver Station phone.
- These programs will be placed within either the **Master** or **Development** packages we will create in a moment depending on their purpose. This helps us keep organized and prevents the mixing of programs that may be started from scratch halfway through the season with the same name and purpose but are either the older or newer versions.

### Creating the packages
This is something we have already done in the tutorial, so I don't need to go on repeating every detail of it, but I will explain the basic things we will do.

Start off by right clicking the `Autonomous` folder and creating a package called `Master`. This folder is for all programs that we will be using in our final product. While will not be using this folder in this tutorial or for a while, it is best to already have it for the day when we do need to have this package available. After creating the `Master` package, create the `Development` package in `Autonomous` as well. This folder is for us to be able to create programs to test the robot in or to have a stash of all previous programs we created throughout the season but ended up not using by the end of it. This will be beneficial when printing out our process for creating the final programs we will place in the Engineering Notebook because it will be able to properly show our process and how our programs changed from the beginning of the season to the end of it. Repeat this same process with the `TeleOp` package.

### Creating the test program
Leave `Autonomous` and `Master` from `TeleOp` alone for now as we are going to be creating the test program to use with the test board in a program we control ourselves with controllers, and this program will be discontinued as soon as we get all the motors that we need to get working to function properly. Right click on `Development` from within `TeleOp` and click **New > Java Class** as always. Call it `TestBoard.java`, then press **OK**. **_DO NOT MAKE THIS PROGRAM ABSTRACT_**. When prompted with the option to add it to Git, press *Yes* as you always would.

The first thing we want to do is type into the class declaration `extends TeleOpMethods`. This will give the same error we have always encountered, so just click on it and follow the instructions to fix it and import `TeleOpMethods.java` into the program. On top of this, as this program is one that is going to be runnable from the phones, we need to add a line that states that the program is in fact meant to be run by typing in `@TeleOp(name = "Test Board", group = "Development")` before the class declaration. With these arguments, when choosing the program to run from the phone, the program should be in its own group (Development) and will display as **Test Board**. You will see Android Studio import the dependency automatically.

The program should now look like this:

```java
package org.firstinspires.ftc.teamcode.Autonomous.Development;

import com.qualcomm.robotcore.eventloop.opmode.TeleOp;

import org.firstinspires.ftc.teamcode.TeleOp.TeleOpMethods;

@TeleOp(name = "Test Board", group = "Development")

public class TestBoard extends TeleOpMethods {

}
```

You will notice that the entire line will now give an error that states `Class 'TestBoard must either be declared abstract or implement abstract method 'loop()' in 'OpMode'`. This is normal. What this is saying is that, because we did not set the program as abstract, it needs the methods that are used by the FTC programs on the phones to actually run your code properly. To fix this problem, you need to add `public void loop()` to the body of your program, like we did with `init()` and `init_loop()` in the `HardwareMap.java` program.

With that last addition, your program should be free of errors, and look like this:

```java
package org.firstinspires.ftc.teamcode.Autonomous.Development;

import com.qualcomm.robotcore.eventloop.opmode.TeleOp;

import org.firstinspires.ftc.teamcode.TeleOp.TeleOpMethods;

@TeleOp(name = "Test Board", group = "Development")

public class TestBoard extends TeleOpMethods {
     public void loop() {

     }
}
```

## 4. Making changes
Now, with the basic structure of the programs ready, we are able to start working on incorporating these programs in with the real life test board. The test board should be installed already, just a couple motors attached to the REV Robotics hubs. For this tutorial, we are going to test the program with two motors.

First off, go back to the `HardwareMap.java` program. This is where we are going to define everything, including these motors we will create now. Within the body, but before the `init()` declaration, we want to create two `DcMotor` objects. Java is an object-oriented programming language, so you will see this happen with all motors, sensors, and any other devices we use. Make sure to set these motors as `public`. The reason for this is that the motors need to be able to be accessed by other programs in other packages, and that is the only way for them to have that happen. You will see Android Studio import the **DcMotor** import for you.

Start by creating the `leftMotor` and `rightMotor` objects like this:

```java
public abstract class HardwareMap extends OpMode {
     //Motors
     public DcMotor leftMotor;
     public DcMotor rightMotor;
```

Now we need to initialize the motors. To do this, we have to go into the `init()` method and make the motors recognizable by the Robot Controller phone. Without this, the motors would technically be in the program but would not show up as motors by the phones because they had never been initialized. Additionally, we want to set the direction of the motors as a good habit to have.

The way we initialize is like so:

```java
public void init() {
          leftMotor = hardwareMap.dcMotor.get("Left Motor");
          rightMotor = hardwareMap.dcMotor.get("Right Motor");

          leftMotor.setDirection(DcMotor.Direction.FORWARD);
          rightMotor.setDirection(DcMotor.Direction.FORWARD);
     }
```

You will notice that the second and third lines are the initializers, while the other two are the program setting the motors' directions. Now, when it comes time for running the program on the phones, the motors will show up as **Left Motor** and **Right Motor**.

Once these motors are initialized, we can go to the `TestBoard.java` program and make them move. Open up `TestBoard.java` and make your `loop()` method look a little like this:

```java
public void loop() {
     leftMotor.setPower(gamepad1.left_stick_y);
     rightMotor.setPower(gamepad1.right_stick_y);
}
```

What we just did there is that we set the powers of both motors to the intensity of the joysticks. If the joysticks were to go further forward, the motors would go faster in that direction. So now if we were to run it, the motors would move in a sort of tank mode with each joystick controlling one motor. While this most likely may not be what we make by the end of the season on our final robot, it is a good example for when you are trying to test the motors on the test board as it is an easy test to create.

## 5. Running
To run the program, click the **Run** button (shaped like a play button) on the top right of the screen. When you click it, a pop up will appear that will list all connected devices. You should plug in the phone, and your phone will appear on the screen. Click it, then click **OK** on the screen to download your program onto the phone.

It should open the program on the phone. Connect the phone to the robot and restart the program. When it opens, click the three dots and click **Configure Robot**. On the top left, click **New** and on the top right click **Scan**. This should scan for all of the connected devices.

The first thing you should see is the device **Expansion Hub Portal 1**. Click on it, and click on **Expansion Hub 2**. Within that, click **Motors**. You should see a list of ports with drop down menus labeled **Nothing** next to them. For port 0 and 1, make sure that is where the motors are plugged into on the physical hubs, and under the drop down menus, put the respective motor for both. In the labels, label port 0 *Left Motor* and port 1 as *Right Motor*. Click done until you see the menu where you scanned for devices, and instead this time click **Save**. Name the configuration as *Test Board*.

In the configuration screen, click **Activate** under *Test Board*, and click the back button. It should restart the robot, and be ready to run.

Connect your gamepad, click **Start+A** on it, and run the program from the other phone. Have fun 😃 