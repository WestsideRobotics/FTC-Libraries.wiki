<br>

# External Libraries in OnBot Java and Blocks

<br>

v01 dated 10/27/2021

## Intro

FTC Blocks and OnBot Java programmers can now use external libraries, starting with SDK 7.0 released for the Freight Frenzy season.  This capability already existed for FTC programmers using Android Studio.

An external library is a collection of specialized software ready for public use, and typically available from a website or repository, called a 'repo'.  You don't need to know its inner workings, just how to use it.  This tutorial shows how to use a library's features in your FTC OpModes.

Note: This new capability exists for an FTC Robot Controller (RC) running Android 7 & and higher.  Moto G 2nd Gen and Moto G 3rd Gen RC phones cannot use this feature.

This tutorial describes how to use external libraries, and provides some simple and real-world examples.

## Overview

It's a simple process with three basic steps.

**Step 1**, find a library with features you want to use, and get its .jar or .aar file.  

**Step 2**, upload that file in OnBot Java

Step 3 has 3 variations, depending on how you plan to use the library.

**Step 3a** assumes you want to use a library function, or _method_, in OnBot Java only.  Namely you are **not** planning to make that method available for Blocks users.

**Step 3b** assumes that you **do** want to provide the library method to a Blocks user, by creating a special Block called a myBlock.  MyBlocks are not new with 7.0, but now you can use library code in that myBlock.  You can create your myBlock to have the exactly same inputs and outputs as the library method, or slightly different inputs and outputs.

**Step 3c** is a special case, where you want to make the library method directly available to the Blocks user, **without creating a myBlock**.  This can be done, if the library is specially annotated by its author.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Libraries/wiki#external-libraries-in-onbot-java-and-blocks]]</i><p>

## Step 1 - Select library, get archive file

There are hundreds of code libraries available on the internet.  In Step 1, you find a library with specialized functions (methods) that you want to use.  Start with a web search, or get suggestions from other FTC teams.

It's best to choose a repo with a well documented interface.  Review its documentation or API, learn what the methods can do, and learn about inputs required and the outputs provided.

If that's something you want to use , then try to find the .jar or .aar file.  The .jar suffix means Java Archive and .aar means a similar format called Android Archive.  This is a compressed file containing the entire collection of code that you want, in a single file.  It's similar to a zip file that you may have used for general web downloads.

If you're having trouble locating that .jar file, or if you're not sure how to use that library, you are encouraged to contact the repo owner or developer.  They often enjoy hearing how programmers plan to use their code, and would be happy to help you get started.  Don't be intimidated, they are often willing to help.

Then just download that .jar or .aar file to local storage such as your laptop or to a team Google drive.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Libraries/wiki#external-libraries-in-onbot-java-and-blocks]]</i><p>

## Step 2 - Upload archive file

Copy the .jar or .aar file to your programming laptop, if the file is not stored there already.

Connect your laptop via Wi-Fi to a Robot Controller device that's running the FTC RC app (version 7.0 or higher).  Open the Chrome browser, and open OnBot Java (see instructions at Program and Manage, on the RC phone or its paired Driver Station device).

In OnBot Java (OBJ) click the upload icon, normally used to upload a regular Java file to the `teamcode` folder.

<p align="center">[[/images/380-upload-icon.png|Upload icon]]
<br><i><b>Upload icon in OnBot Java</b></i><p>

Instead, select the .jar or .aar library file to upload from the laptop.

OnBot Java will recognize that it's an archive file, and will automatically create a folder called `ExternalLibraries`.  This folder will appear above the `teamcode` folder. 

<p align="center">[[/images/400-folder-and-wrench.png|ExternalLibraries folder and Build Everything icon]]
<br><i><b>ExternalLibraries folder and Build Everything icon</b></i><p>

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Libraries/wiki#external-libraries-in-onbot-java-and-blocks]]</i><p>

## Step 3 - Programming

The programming step has several variations depending on how you're planning to use the External Library code.

**Step 3A** assumes you want to use the library method only in your Java program or OpMode, and **not** provide it to Blocks users.  Or perhaps your team doesn't work with Blocks at all.

So, you can just start programming!  

First import the class. You know the class name because you read about it in the library documentation.  And you know the method names and how they work, including the inputs and outputs (and their Java types).  This tutorial does not offer Java programming instruction.

Remember, when all your programming is finished, click the `Build Everything` icon (see image above).

In **Step 3B** you create a myBlock, which can modify the library method, or not.  It depends on the functionality you want to provide to your Blocks programmer.

**Unmodified** means that your myBlock simply calls the library method, using exactly the same inputs and outputs.  This might be called a _wrapper method_.

Or, your myBlock can use the library method as a **utility function**, performing a specific task in or for your larger myBlock method.  In other words, your myBlock **supplements** what the library method can do.

Alternatively, the library method might have **more** parameters than your Blocks user needs, so you want a **simpler** interface.  Your OBJ code can satisfy extra parameters without exposing them to the user of your myBlock.

As a reminder, creating a myBlock requires only these two items:

 - Extend your existing OpMode class with ```BlocksOpModeCompanion```. 
 - Place the annotation ```@ExportToBlocks``` immediately before each myBlock method.

For more info, see the separate myBlock tutorial [here](https://github.com/WestsideRobotics/FTCmyBlocks/wiki).


**Step 3C** assumes you simply want to provide the library methods **directly** to the Blocks user, without even creating a myBlock.  In fact this doesn't need a specific OnBot Java file at all.

You must ask the library developer to add two FTC annotations, then provide you a fresh .jar or .aar file.  The changes are:

 - Place the annotation ```@org.firstinspires.ftc.robotcore.external.ExportClassToBlocks``` before the library class declaration.

 - Place the annotation ```@org.firstinspires.ftc.robotcore.external.ExportToBlocks``` before each library method to be exposed (shared or passed through to Blocks).

When you have that file with its annotations, upload it in OnBot Java, and click `Build Everything`.  That's it!

It doesn't matter which Java file (if any) is currently open in OBJ; no such file is needed for this feature.  The Blocks user will see those library-annotated "pass-through" methods appear in the Blocks toolbox (menu), with the method's actual inputs and outputs.

See further below for examples of these 3 steps.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Libraries/wiki#external-libraries-in-onbot-java-and-blocks]]</i><p>

## Blocks User Training and Documentation

For Step 3B or Step 3C, the Blocks user must learn how to use the new myBlocks or the new pass-through Blocks.  That's your job, as the Java developer who created this feature.

Start with good documentation.  For myBlocks, use the existing tools to make helpful labels (for variables), clear tooltips and detailed comments.  The comments appear in a text box after clicking the blue question-mark icon on that Block.  Tell your users it's there.

Image: block with icon (and tooltip and goodlabels?

Meet with the Blocks programmer(s) to explain the new features.  Consider writing a short description, for their future reference.  Encourage users to give you feedback, to improve your code.  Congratulations, you are now a Java developer!

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Libraries/wiki#external-libraries-in-onbot-java-and-blocks]]</i><p>

## Examples

The first example uses a very basic "homemade" library called OBJ Math Functions.  To get your own copy, click the Download button [here](https://github.com/WestsideRobotics/FTC-Libraries/blob/main/Libraries/ObjMathFunctions.jar).

This library is **not annotated** specifically for FTC use.  You can use it in OnBot Java only (Step 3A), **or** you can create a myBlock (Step 3B) to share its features with Blocks programmers.  Lacking annotations, this library does not provide direct "pass-through" methods (Step 3C) to Blocks.

The library contains a class called ```com.google.ftc.software.obj.MoreMath```, with methods ```sum```, ```min```, ```max```, ```average```, and ```hypot```.  You can easily guess that these methods accept 2 numeric inputs, and provide 1 numeric output.

Under Step 3A, you would use, for example, the ```average``` method for your own OnBot Java programming, not providing it to Blocks.

Add this to your list of import statements:
```java
import com.google.ftc.software.obj.MoreMath;
```

Then simply use the method in your Java code:
```java
int A = 5;
int B = 7;
int myTotal = MoreMath.average(A, B);
```

Under Step 3B, let's create your own Average Block (even though regular FTC Blocks can easily do this already).

First, extend the class:
```java
public class librariesExample extends BlocksOpModeCompanion {
```

The myBlock method might read:
```java
@ExportToBlocks (
comment = "This myBlock returns the average of 2 numeric inputs.",
tooltip = "average 2 inputs",
parameterLabels = {"value 1", "value 2"}
    )
    public static double myAverage(double input1, double input2) {
           return MoreMath.average(input1, input2);
           }
```

This myBlock contains only the library method and uses the same inputs and output.  This is considered a 'wrapper method'.

Note that myAverage is a ```static``` method, required for all myBlock methods.  Learn more about myBlocks [here](https://github.com/WestsideRobotics/FTCmyBlocks/wiki).

Here is the myBlock that will appear in the Blocks toolbox (menu):

<p align="center">[[/images/500-myBlock-average.png|myBlock average]]
<br><i><b>myBlock using library method MoreMath.average</b></i><p>


<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Libraries/wiki#external-libraries-in-onbot-java-and-blocks]]</i><p>

Now let's try another "homemade" library that **does** already contain the FTC annotations.  This one is called Integer Math; click the Download button [here](https://github.com/WestsideRobotics/FTC-Libraries/blob/main/Libraries/JniMathFunctions.aar).

This library contains a class name ```com.google.ftc.software.jni.IntegerMath```, with public methods ```add```, ```subtract```, ```multiply``` and ```divide```.

This library **is annotated** specifically for FTC use, as described above.  Its 4 "pass-through" methods will automatically appear as Blocks:

<p align="center">[[/images/510-Integer-Math-Blocks.png|Integer Math Blocks]]
<br><i><b>Pass-through methods from the Integer Math annotated library</b></i><p>

You **could** also use these methods in OnBot Java, including to create a myBlock.  This might be needed only if you want to also provide a custom version of a pass-through method.  But you don't need **any** OnBot Java file to support this library or its methods; that's done automatically by OnBot Java when it processes the library at upload.

Here are three other "homemade" libraries, all **annotated**.  Feel free to experiment with these.

- [JavaMathFunctions.jar](https://github.com/WestsideRobotics/FTC-Libraries/blob/main/Libraries/JavaMathFunctions.jar) contains a class name ```com.google.ftc.software.java.MoreMath```, with public methods ```average```, ```hypot```, ```min```, ```max``` and ```sum```.

- [RevPotentiometer.aar](https://github.com/WestsideRobotics/FTC-Libraries/blob/main/Libraries/RevPotentiometer.aar) contains a class named ```com.google.ftc.hardware.rev.RevPotentiometer```, which is a hardware device class for the REV Potentiometer. After the .aar file has been uploaded, configure your robot's Analog Input Devices and choose REV Potentiometer. It has a public method named ```getRotation```.

- [SillyRevTouchSensor.aar](https://github.com/WestsideRobotics/FTC-Libraries/blob/main/Libraries/SillyRevTouchSensor.aar) contains a class named ```com.google.ftc.hardware.sillyrev.SillyRevTouchSensor```, which is a hardware device class for the REV Touch Sensor. After the .aar file has been uploaded, configure your robot's Digital Devices and choose Silly REV Touch Sensor. It has a public method named ```isPressed```.

=============

https://jar-download.com/artifacts/org.apache.commons/commons-math3

https://javadoc.io/doc/org.apache.commons/commons-math3/latest/index.html

https://stackoverflow.com/questions/30883702/guidance-needed-on-using-apache-commons-math

https://commons.apache.org/proper/commons-math/userguide/stat.html#a1.3_Frequency_distributions

https://javadoc.io/doc/org.apache.commons/commons-math3/latest/org/apache/commons/math3/stat/Frequency.html



<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Libraries/wiki#external-libraries-in-onbot-java-and-blocks]]</i><p>

## Special Case

Omit pass-through Blocks for an FTC-annotated library
You might prefer to provide **only** myBlocks to your Blocks programmers, even if the library is annotated for direct pass-through.  For example you might feel that your myBlocks design and documentation are easier to work with.
By simply deleting the uploaded library from OnBot Java, the direct Blocks are gone. The myBlocks remain and still work, because the SDK cannot re-build (`Build Everything` does not work). But then you as OBJ programmer cannot continue working, at least not making clean builds.
 
A solution is for the Blocks programmers and the OnBot Java programmers (you) to work on separate RC devices.  Download the Java files work to the laptop hard drive, delete the .jar file in OBJ, then hand off the RC device to the Blocks programmers.  They can connect that RC device to their own laptop, and program in Blocks.  The direct Blocks will not appear.
Meanwhile connect the Java programming laptop to another RC device, and re-upload the Java files (and .jar files).  Back in business!
If you forgot to delete the .jar file in OBJ, they can be deleted manually from the RC device used by the Blocks programmers.  Use a file manager app, or plug into a laptop with the phone set to "transfer files" (MTP) mode.  Navigate to the FIRST folder, and simply delete the .jar file.  There's no need to also delete the subfolder with the same name.
If that laptop is shared by you and the Blocks programmers, you could re-upload the .jar file whenever needed for your OnBot Java programming sessions.  When finished, click `Build Everything`, then delete the .jar file.  The Blocks software will run your myBlocks using that library's methods, but will not display the actual pass-through Blocks.

Another scenario: two laptops and only one RC device.  Both laptops can connect to the Wi-Fi network of the RC device (yes, that works!).  One laptop can work in Blocks, while the other works in OnBot Java.  When an annotated library is deleted in OBJ after `Build Everything`, the direct Blocks won't appear.  If that library is then re-uploaded in OBJ, programming can continue. Repeat the Build/delete/re-upload cycle as needed.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Libraries/wiki#external-libraries-in-onbot-java-and-blocks]]</i><p>

## Benefits

Obviously this provides advanced functions previously available only to Android Studio teams.

Secondly, more of your team members can continue programming the robot in Blocks.  Meanwhile other students, if they want to, can advance their Java skills and still contribute to the team's actual robot programming.

So often FTC teams have 1 student who has moved far ahead with their Java skills, and becomes the team programmer -- the _**only**_ programmer, and nobody else has the chance to learn and contribute basic programming.

This can allow a new possible arrangement: "nobody is left out, and nobody is held back".

As a third benefit, judges love to hear about Outreach.  For example you could develop useful Blocks for beginner teams.  Or you share ideas and tips with other advanced teams who are doing the same kind of development.  Thirdly you are encouraged to communicate with library developers.  This is a good opportunity for real-world interaction with specialists, sharing your needs, and receiving expert guidance.  Scientists, engineers, doctors, entrepreneurs -- nobody needs to reinvent the wheel. Professional life is built on these interactions.


<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Libraries/wiki#external-libraries-in-onbot-java-and-blocks]]</i><p>


## Advanced

Here are some technical details that might apply to very advanced use of the external libraries feature.  Most teams will not need to refer to these items.

- .aar files with assets are not supported
- External libraries can include .so files for native code
- External libraries can add new hardware devices with these annotations:
```java
com.qualcomm.robotcore.hardware.configuration.annotations.AnalogSensorType
com.qualcomm.robotcore.hardware.configuration.annotations.DeviceProperties
com.qualcomm.robotcore.hardware.configuration.annotations.DigitalIoDeviceType
com.qualcomm.robotcore.hardware.configuration.annotations.I2cDeviceType
com.qualcomm.robotcore.hardware.configuration.annotations.MotorType
com.qualcomm.robotcore.hardware.configuration.annotations.ServoType
```

- External libraries can add new functionality to the Robot Controller with these annotations:
```java
org.firstinspires.ftc.ftccommon.external.OnCreate
org.firstinspires.ftc.ftccommon.external.OnCreateEventLoop
org.firstinspires.ftc.ftccommon.external.OnCreateMenu
org.firstinspires.ftc.ftccommon.external.OnDestroy
org.firstinspires.ftc.ftccommon.external.WebHandlerRegistrar
```

=========

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Libraries/wiki#external-libraries-in-onbot-java-and-blocks]]</i><p>

<i>Questions, comments and corrections to westsiderobotics@verizon.net</i>

