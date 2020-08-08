## Requirements
* At least one Nintendo Switch Joy Con
* A Bluetooth adapter compatible with Joy Con
* Unreal Engine 4.25.x (It is possible that it works in previous versions)

## Known issues
* Rumble is not yet supported.
* When connecting a Joy Con in the editor it will remain connected even after the simulation/play is over ~~and will stop working when playing again, the only solution is to detach and disconnect all Joy Cons when starting the game and connect them again.~~ A workaround is to call the new ResumeJoyConConnection node in the BeginPlay event.
* The accelerometer, gyroscope and IMU don't seem to be updating at 60 hz.

## First step
### Cloning the repository
Clone the repository and you're ready to go to the next step.

### Importing to an existing project
1. Clone the repository
2. Convert your project to C++ (If it is only a blueprint)
3. Copy the `Plugins` folder inside the repository to your project's root folder
4. Right click on your project's `<name>.uproject` and select "Generate Visual Studio project files"
5. Open the project in Visual Studio (Recommended) or your preferred IDE
6. Compile your project, if all goes well you are ready to proceed 😸

## Second step
Now it's time to pair the joy cons with the operating system.
If you experience difficulty you can follow the tutorial below.

[How to connect a Nintendo Switch controller to your PC](https://www.digitaltrends.com/gaming/how-to-connect-a-nintendo-switch-controller-to-a-pc/)

After pairing you will need to create code for the controls to connect to the plugin.

You can use the following examples:

### Connect and Attach
![Code example.](https://github.com/jpdante/UE4-JoyConDriver/blob/master/Wiki/ConnectExample.png)
[Code for Ctrl + C and Ctrl + V](https://github.com/jpdante/UE4-JoyConDriver/blob/master/Wiki/ConnectExample.txt)

### Disconnect and Detach
![Code example.](https://github.com/jpdante/UE4-JoyConDriver/blob/master/Wiki/DisconnectExample.png)
[Code for Ctrl + C and Ctrl + V](https://github.com/jpdante/UE4-JoyConDriver/blob/master/Wiki/DisconnectExample.txt)

**Keep in mind that these examples are not recommended for production.**
**In addition there is a problem with the joy cons stop working when using the editor as mentioned at the top of this page.**

### Other information
In the future I plan to add an example with the correct code and try to fix the problem with the editor.

Please do not confuse the **Controller Index input with the Array Index output pin inside the for each** as it does not contain the correct Device ID and will result in an error.
