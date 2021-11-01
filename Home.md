<br>

# External Libraries in OnBot Java and Blocks

<br>

DRAFT v01 dated 10/31/2021

## Intro

FTC Blocks and OnBot Java programmers can use external libraries, starting with SDK 7.0 released for the Freight Frenzy season.  This capability previously existed for FTC programmers using Android Studio.

An external library is a collection of specialized software ready for public use, and typically available from a website or repository, called a 'repo'.  You don't need to know its inner workings, just what it does and how to use it.

This beginner-level tutorial shows how to incorporate a library's features into your FTC OpModes, and provides simple examples.  It does not teach Java.

Many thanks to [Liz Looney](https://github.com/lizlooney) who developed this capability, along with myBlocks and many other useful features of FTC software.


_Note: This new capability exists for an FTC Robot Controller (RC) running Android 7 & and higher.  Moto G 2nd Gen and Moto G 3rd Gen RC phones cannot use this feature._

## Overview

It's a simple process with three basic steps.

**Step 1**, find a library with features you want to use, and get its .jar or .aar file.  

**Step 2**, upload that file in OnBot Java

Step 3 has three variations, depending on your planned use of the library.

**Step 3A** assumes you want to use a library function, or _method_, in OnBot Java only.  Namely you are **not** planning to make that method available for Blocks users.

**Step 3B** assumes that you **do** want to provide the library method to a Blocks user, by creating a special Block called a myBlock.  MyBlocks are not new with 7.0, but now you can use library code in that myBlock.  You can create your myBlock to have the exactly same inputs and outputs as the library method, or slightly different inputs and outputs.

**Step 3C** is a different scenario, where the library method is made available directly to the Blocks user, **without creating a myBlock**.  This can be done, if the library is specially annotated by its author.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Libraries/wiki#external-libraries-in-onbot-java-and-blocks]]</i><p>

## Step 1 - Select library, get archive file

There are hundreds of code libraries available on the internet.  In Step 1, you find a library with specialized functions (methods) that you want to use.  Start with a web search, or get suggestions from other FTC teams.

It's best to choose a repo with a well documented interface.  Review its documentation or API, learn what the methods can do, and learn about inputs required and output provided.

If that's something you want to use, then try to find the .jar or .aar file.  The `.jar` suffix means Java Archive and `.aar` means a similar format called Android Archive.  This is a compressed file containing the entire collection of code that you want, in a single file.  It's similar to a _zip file_ that you may have used for general web downloads.

If you're having trouble locating that .jar file, or if you're not sure how to use that library, you are encouraged to contact the repo owner or developer.  They often enjoy hearing how programmers plan to use their code, and would be happy to help you get started.  Don't be intimidated, they are often willing to help.

Then just download that .jar or .aar file to local storage such as your laptop or to a team Google drive.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Libraries/wiki#external-libraries-in-onbot-java-and-blocks]]</i><p>

## Step 2 - Upload archive file

Copy the .jar or .aar file to your programming laptop, if the file is not stored there already.

Connect your laptop via Wi-Fi to a Robot Controller device that's running the FTC RC app, version 7.0 or higher.  Open the Chrome browser, and open OnBot Java (see instructions at `Program and Manage`, on the RC phone or its paired Driver Station device).

In OnBot Java (OBJ) click the **upload icon**, normally used to upload a regular Java file to the `teamcode` folder.

<p align="center">[[/images/380-upload-icon.png|Upload icon]]
<br><i><b>Upload icon in OnBot Java</b></i><p>

Instead of a Java file, select the .jar or .aar library file to upload from the laptop.

OnBot Java will recognize that it's an archive file, and will automatically create a folder called `ExternalLibraries`.  This folder will appear above the `teamcode` folder. 

<p align="center">[[/images/400-folder-and-wrench.png|ExternalLibraries folder and Build Everything icon]]
<br><i><b>ExternalLibraries folder and Build Everything icon</b></i><p>

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Libraries/wiki#external-libraries-in-onbot-java-and-blocks]]</i><p>

## Step 3 - Programming

The programming step has several variations depending on how you're planning to use the External Library code.

**Step 3A** assumes you want to use the library method only in your Java program or OpMode, and **not** provide it to Blocks users.  Or perhaps your team doesn't work with Blocks at all.

So, you can just start programming!  

First import the class. You know the **class name** because you read about it in the library documentation.  And you know the **method names** and how they work, including the inputs and outputs (and their Java types).  This tutorial does not offer Java programming instruction.

Remember, when all your programming is finished, click the `Build Everything` icon (see image above).

In **Step 3B** you create a myBlock, which can modify the library method, or not.  It depends on the functionality you want to provide to your Blocks programmer.

**Unmodified** means that your myBlock simply calls the library method, using exactly the same inputs and outputs.  This might be called a _wrapper method_.

Or, your myBlock can use the library method as a **utility function**, performing a specific task in or for your larger myBlock method.  In other words, your myBlock **supplements** what the library method can do.

Alternatively, the library method might have **more** parameters than your Blocks user needs, so you want a **simpler** interface.  Your OBJ code can satisfy extra parameters without exposing them to the user of your myBlock.

As a reminder, creating a myBlock requires only these two items:

 - Extend your existing OpMode class with ```BlocksOpModeCompanion```. 
 - Place the annotation ```@ExportToBlocks``` immediately before each myBlock method.

For more info, see the separate myBlock tutorial [here](https://github.com/WestsideRobotics/FTCmyBlocks/wiki).

**Step 3C** assumes the library methods should be provided **directly** to the Blocks user, without even creating a myBlock.  This scenario doesn't need to be enabled with your Java code at all.

Instead you must ask the **library developer** to add two FTC annotations, then provide you a fresh .jar or .aar file.  The changes are:

 - Place the annotation ```@org.firstinspires.ftc.robotcore.external.ExportClassToBlocks``` before the library class declaration.

 - Place the annotation ```@org.firstinspires.ftc.robotcore.external.ExportToBlocks``` before each library method to be exposed (shared or passed through to Blocks).

When you have that file with its annotations, upload it in OnBot Java, and click `Build Everything`.  That's it!

It doesn't matter which Java file (if any) is currently open in OBJ; no such file is needed for this feature.  Those library-annotated "pass-through" methods will automatically appear in the Blocks toolbox (menu), with the method's actual inputs and outputs.

See further below for examples of these 3 scenarios.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Libraries/wiki#external-libraries-in-onbot-java-and-blocks]]</i><p>

## User Training & Documentation

For Step 3B or Step 3C, your **Blocks users** must be taught how to use the new myBlocks or the new pass-through Blocks.  That's **your job**, as the Java developer who created this feature.

Start with good documentation.  For myBlocks, use the existing tools to make helpful labels (for variables), clear tooltips and detailed comments.  The comments appear in a text box that expands after clicking the blue question-mark icon on that Block.  Tell your users it's there.

<p align="center">[[/images/450-wiggle-myBlock.png|wiggle servo myBlock]]
<br><i><b>myBlock documented using comment, tooltip and input labels</b></i><p>

Meet with your team's Blocks programmer(s) to explain the new features.  Consider writing a short description, for their future reference.  Encourage users to give you feedback, to improve your code.  Congratulations, you are now a Java developer!

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Libraries/wiki#external-libraries-in-onbot-java-and-blocks]]</i><p>

## Benefits

Obviously this External Libraries feature provides advanced functions previously available only to Android Studio teams.

Secondly, more of your team members can continue programming the robot in Blocks.  Meanwhile other students (like you), if they want to, can advance their Java skills and still contribute to the team's actual robot programming.

Often, FTC teams have one student who has moved far ahead with their Java skills, and becomes the team programmer -- the _**only**_ programmer.  Then nobody else has the chance to learn and contribute basic programming.

This feature can allow a new arrangement: "nobody is left out, and nobody is held back".

As a third benefit, FTC judges love to hear about Outreach.  For example your team could develop useful Blocks for beginner teams.  Or, you share ideas and tips with other advanced teams who are doing the same kind of development.  And, you are encouraged to communicate with library developers.  This is a good opportunity for real-world interaction with specialists: sharing your needs, and receiving expert guidance.  Scientists, engineers, doctors, entrepreneurs -- nobody needs to reinvent the wheel. Professional life is built on these interactions.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Libraries/wiki#external-libraries-in-onbot-java-and-blocks]]</i><p>

## Example 1 - non-annotated library

The first example uses a very basic "homemade" library called Geometry For OBJ.  To get your own copy, click the Download button [here](https://github.com/WestsideRobotics/FTC-Libraries/blob/main/Libraries/GeometryForObj.jar).

As with any current real-world library, this one is **not annotated** for FTC use.  You can use it in OnBot Java only (Step 3A), **or** you can create a myBlock (Step 3B) to share its capabilities with Blocks programmers.  Lacking annotations, this library does not provide direct "pass-through" methods (Step 3C) to Blocks.

This library contains a class called ```com.example.google.ftc.Geometry```, with three methods:
- ```circleCircumference()``` accepts radius, returns circumference
- ```circleArea()``` accepts radius, returns area
- ```hypot()``` accepts 2 lengths, returns hypotenuse of right triangle

Under **Step 3A**, you would use, for example, the ```hypot()``` method for your own OnBot Java programming, not providing it to Blocks.

Add this to your list of import statements:
```java
import com.example.google.ftc.Geometry;
```

Then simply use the method in your Java code:
```java
double A = 3.0;
double B = 4.0;
double myHypotenuse = Geometry.hypot(A, B);
```

Under **Step 3B**, let's create your own custom Block called "myHypotenuse".  _This is just an exercise; regular FTC Blocks could easily calculate this value._

You will still need the ```import``` statement, same as above in Step 3A.

Then, extend the main class:
```java
public class librariesExample extends BlocksOpModeCompanion {
```

The myBlock method might read:
```java
@ExportToBlocks (
    comment = "This myBlock returns the hypotenuse (longest side) of the right triangle" +
              " with legs whose lengths are specified by the two given numbers.",
    tooltip = "calculate hypotenuse of 2 sides",
    parameterLabels = {"side a", "side b"}
)
public static double myHypotenuse(double a, double b) {
    return Geometry.hypot(a, b);
}
```

This myBlock contains only the library method and uses the same inputs and output, an example of a 'wrapper method'.

Note that myHypotenuse() is a ```static``` method, required for all myBlock methods.  Also note that parameter labels are allowed to be different than the actual method parameters.  Learn more about myBlocks [here](https://github.com/WestsideRobotics/FTCmyBlocks/wiki).

Here is the myBlock that will appear in the Blocks toolbox (menu):

<p align="center">[[/images/460-myHypotenuse-myBlock.png|myHypotenuse myBlock]]
<br><i><b>myBlock using library method Geometry.hypot()</b></i><p>

On your own, you can try this with the two remaining methods.  Use myBlocks to show telemetry output of various input values.

<p align="center">[[/images/470-myBlocks-telemetry.png|myBlocks telemetry]]
<br><i><b>Telemetry of myBlocks using Geometry library</b></i><p>

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Libraries/wiki#external-libraries-in-onbot-java-and-blocks]]</i><p>

## Example 2 - FTC-annotated library

Now let's try another "homemade" library that **does** already contain the FTC annotations.  This one is called Integer Math; click the Download button [here](https://github.com/WestsideRobotics/FTC-Libraries/blob/main/Libraries/JniMathFunctions.aar).

This library contains a class name ```com.google.ftc.software.jni.IntegerMath```, with public methods ```add```, ```subtract```, ```multiply``` and ```divide```.

This library **is annotated** specifically for FTC use, as described above.  Its 4 "pass-through" methods will automatically appear as Blocks:

<p align="center">[[/images/510-Integer-Math-Blocks.png|Integer Math Blocks]]
<br><i><b>Pass-through methods from the Integer Math annotated library</b></i><p>

You **could** also use these methods in OnBot Java, including to create a myBlock.  For example, perhaps you want to also provide a custom version of a pass-through method.  But you **don't need** an OnBot Java file to support this library or its methods; that's done automatically by OnBot Java when it processes the library at upload.

What if you have an FTC-annotated library, and don't want **any** of its methods to appear as a Blocks pass-through?  Just `Build Everything`, then delete the .jar file.

Here are three other "homemade" libraries, all **annotated**.  Feel free to experiment with these.

- [JavaMathFunctions.jar](https://github.com/WestsideRobotics/FTC-Libraries/blob/main/Libraries/JavaMathFunctions.jar) contains a class name ```com.google.ftc.software.java.MoreMath```, with public methods ```average```, ```min```, ```max```, ```sum```, and ```hypot``` (for hypotenuse or radius of X and y values).

- [RevPotentiometer.aar](https://github.com/WestsideRobotics/FTC-Libraries/blob/main/Libraries/RevPotentiometer.aar) contains a class named ```com.google.ftc.hardware.rev.RevPotentiometer```, which is a hardware device class for the [REV Potentiometer](https://www.revrobotics.com/rev-31-1155/). After the .aar file has been uploaded, configure your robot's Analog Input Devices and choose `REV Potentiometer`. It has a public method named ```getRotation```.

- [SillyRevTouchSensor.aar](https://github.com/WestsideRobotics/FTC-Libraries/blob/main/Libraries/SillyRevTouchSensor.aar) contains a class named ```com.google.ftc.hardware.sillyrev.SillyRevTouchSensor```, which is a hardware device class for the [REV Touch Sensor](https://www.revrobotics.com/rev-31-1425/). After the .aar file has been uploaded, configure your robot's Digital Devices and choose `Silly REV Touch Sensor`. It has a public method named ```isPressed```.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Libraries/wiki#external-libraries-in-onbot-java-and-blocks]]</i><p>


=============

## Example 3 - Real-world libraries

External Libraries have unique content and structure.  Each may pose special challenges as you try to use it for FTC.  Communication with the library developer will be very helpful, perhaps essential.

Ideally, the library's .jar or .aar file encompasses all the classes you'll need.  A good example is EasyOpenCV, designed and ready for FTC use.  See the simple instructions [here](https://github.com/OpenFTC/EasyOpenCV#installation-instructions-onbotjava).

General, non-FTC libraries might involve a longer journey.  Let's begin by seeking a simple example that doesn't require interfaces to robot hardware or vision processing.  Math libraries are a good place to start.  

[Apache Commons](https://commons.apache.org/) is a vast public repo, basically a library of libraries, focused on the Java programming language.  Browsing there, let's pick a math topic at random... **geometry**!  Who doesn't like geometry?

Browsing further, from [here](https://commons.apache.org/proper/commons-geometry/), we arrive [here](https://commons.apache.org/proper/commons-geometry/userguide/index.html#euclidean).  The first Example seems straightforward, circled in green.

<p align="center">[[/images/680-Euclidean-Examples.png|Euclidean Examples]]
<br><i><b>Simple example, method named `contains()`</b></i><p>

The green circled method `Interval.contains()` returns a Boolean (true or false) indicating whether a value is contained inside a range.  Simple, right?  Let's focus on that method as our testing goal.

Two things, circled in yellow above, must be done before using `contains()`.

- The range must be pre-defined using a method `Interval.of()`, which takes three parameters: range low limit, range high limit, and `precision`.
- We must specify `precision`, which (we will soon learn) evaluates edge cases near the range limits; computers sometimes convert the number "4" into, say, 3.9999999 or 4.0000001.

Having selected our goal, we must now find the relevant .jar or .aar file.  Clicking the Downloads link brings us [here](https://commons.apache.org/proper/commons-geometry/download_geometry.cgi).  We want Binaries, not Source.

There are no .jar or .aar files listed here, but anyway we download [commons-geometry-1.0-bin.zip](https://dlcdn.apache.org//commons/geometry/binaries/commons-geometry-1.0-bin.zip).  Right-click the zip file, choose "Extract All..." (or equivalent on your computer).  We see that the zip file contains not just one, but **15 .jar files**!  There's also a "docs" folder containing this library's documentation, the offline version of the website content.

The .jar files are organized into 5 categories, or [Project Modules](https://commons.apache.org/proper/commons-geometry/modules.html):
- Geometry Core
- Geometry Euclidean
- Geometry Spherical
- Geometry IO Core
- Geometry IO Euclidean

We assume or guess that the .jar files of interest are the basic Module .jar files, not the javadoc.jar and sources.jar that accompany each Module.

But which one of the five should be uploaded to OnBot Java?  For better understanding, let's review the documentation in more detail.  Our target method was found under the Euclidean heading, so click the Module called [Euclidean](https://commons.apache.org/proper/commons-geometry/commons-geometry-euclidean/index.html), then [Javadoc](https://commons.apache.org/proper/commons-geometry/commons-geometry-euclidean/javadocs/api-1.0/index.html).

<p align="center">[[/images/700-Javadoc-Euclidean.png|Javadoc Euclidean]]
<br><i><b>Javadoc showing Euclidean library, with class Interval listed at left</b></i><p>

In the All Classes list at the left side, click on `Interval`.

<p align="center">[[/images/710-Javadoc-Interval.png|Javadoc Interval]]
<br><i><b>Javadoc showing Interval class, with methods contains() and of()</b></i><p>

This page shows the full classpath as `org.apache.commons.geometry.euclidean.oned.interval`.  We'll need that classpath later in OBJ, for the `import` statement.  This also suggests we should upload the `geometry.euclidean` .jar file.

We see our target, the yellow-circled method `Interval.contains()`.  It's not `static`, so we will need to instantiate class `Interval`.  In the website example, that was the object `closed`.

Also see the yellow-circled method `Interval.of()`, with its third parameter of type `Precision.DoubleEquivalence`.  Clicking that type's link displays this page:

<p align="center">[[/images/740-Javadoc-DoubleEquivalence.png|Javadoc DoubleEquivalence]]
<br><i><b>Javadoc showing Precision.DoubleEquivalence interface</b></i><p>

Here we learn something important: this class or interface is from a different package (Module) named `numbers.core`.  Namely, our target methods in class `Interval` **depend on** a class not included in `geometry.euclidean`.  Such **dependencies** may arise with External Libraries, forcing you to incorporate additional .jar files.

We don't have that .jar file, so look at the [Apache Components list](https://commons.apache.org/components.html), click [Numbers](https://commons.apache.org/proper/commons-numbers/), then [Downloads](https://commons.apache.org/proper/commons-numbers/download_numbers.cgi) to get [commons-numbers-1.0-bin.zip](https://dlcdn.apache.org//commons/numbers/binaries/commons-numbers-1.0-bin.zip).  Unzip to find 33 .jar files, including `numbers.core` -- good!

We can also see the OBJ `import` classpath will be `org.apache.commons.numbers.core.Precision`.

And, this page explains the purpose of specifying precision.  Example: for the interval 3.0 to 4.0, `contains(4.001)` returns `true` if precision is set to 0.01.

So far, it seems we can reach our goal by uploading these files in OnBot Java:

- commons-geometry-euclidean-1.0.jar (to access methods of `Interval` class)
- commons-numbers-core-1.0.jar (to access `Precision.DoubleEquivalence`)

Run that code, get an error, also needs:

- commons-geometry-core-1.0.jar 

We now see the blurb about "core" modules.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/FTC-Libraries/wiki#external-libraries-in-onbot-java-and-blocks]]</i><p>

==================

https://jar-download.com/artifacts/org.apache.commons/commons-math3

https://javadoc.io/doc/org.apache.commons/commons-math3/latest/index.html

https://stackoverflow.com/questions/30883702/guidance-needed-on-using-apache-commons-math

https://commons.apache.org/proper/commons-math/userguide/stat.html#a1.3_Frequency_distributions

https://javadoc.io/doc/org.apache.commons/commons-math3/latest/org/apache/commons/math3/stat/Frequency.html

===============
## Advanced

Here are some technical details that might apply to very advanced use of the External Libraries feature.  Most teams won't use these items, not covered in this basic tutorial.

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

