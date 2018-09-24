# Basic Functions for Android Studio
### `getRuntime()`
The amount of time that progressed since the program began running

Example:
```java
telemetry.addLine("Time since clicked \'Run\': " + getRuntime());

timer = getRuntime();
telemetry.addLine("Beginning 5 second timer...");
while (getRuntime() - timer == 5) {
     telemetry.addLine("5 second timer completed");
}
```
Output:
```
Time since clicked 'Run': 0.1288
Beginning 5 second timer...
5 second timer completed
```
***

* State the package (folder in which the rest of the programs shared are in) when interacting with other programs
* Import dependencies
* State if the program is an Autonomous or TeleOp program, its name, and optionally its group
* State the differences in how you write an Autonomous vs how you write a TeleOp program
* State differences in Linear vs OpMode programming for Autonomous
* Talk about the structure we will use
* Telemetry
* The run structure of the program during a match and what happens in the code (init, init_loop, program)