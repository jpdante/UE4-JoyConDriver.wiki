## Available functions:
* [Attach Joy Con](#attach-joy-con)
* [Connect Joy Con](#connect-joy-con)
* [Detach Joy Con](#detach-joy-con)
* [Disconnect Joy Con](#disconnect-joy-con)
* [Resume Joy Con Connection](#resume-joy-con-connection)
* [Get Attached Joy Cons](#get-attached-joy-cons)
* [Get Connected Joy Cons](#get-connected-joy-cons)
* [Get Joy Con Accelerometer](#get-joy-con-accelerometer)
* [Get Joy Con Gyroscope](#get-joy-con-gyroscope)
* [Get Joy Con Vector](#get-joy-con-vector)
* [Re Center Joy Con](#re-center-joy-con)
* [Search for Joy Cons](#search-for-joy-cons)
* [Set Joy Con Filter Coefficient](#set-joy-con-filter-coefficient)
* [Set Joy Con Grip Mode](#set-joy-con-grip-mode)

## Attach Joy Con
![Blueprint node example.](https://github.com/jpdante/UE4-JoyConDriver/blob/master/Wiki/AttachJoyCon.png)

Initializes controller and starts sending commands to UE4.
### Input
* `Integer` Controller Index - Can be obtained using the structure [Joy Con Information](https://github.com/jpdante/UE4-JoyConDriver/wiki/Blueprint-Structures#joy-con-information)
* `Integer` Grip Index - It can be a number from 0 to 7, it is used to select the player.
### Output
* `Bool` Success - Returns true if executed successfully.

## Connect Joy Con
![Blueprint node example.](https://github.com/jpdante/UE4-JoyConDriver/blob/master/Wiki/ConnectJoyCon.png)

Opens a HID connection to the controller via Bluetooth and initializes the controller parameters.
### Input
* `Joy Con Information` Joy Con Information
* `Bool` Use Imu - Enable the IMU (Inertial Measurement Unit)
* `Bool` Use Localize - Enable the accelerometer and gyroscope.
* `Float` Alpha - Sets the controller filter coefficient.
### Output
* `Bool` Success - Returns true if executed successfully.

## Detach Joy Con
![Blueprint node example.](https://github.com/jpdante/UE4-JoyConDriver/blob/master/Wiki/DetachJoyCon.png)

De-initialize control and stop sending commands to UE4.
### Input
* `Integer` Controller Index - Can be obtained using the structure [Joy Con Information](https://github.com/jpdante/UE4-JoyConDriver/wiki/Blueprint-Structures#joy-con-information)
### Output
* `Bool` Success - Returns true if executed successfully.

## Disconnect Joy Con
![Blueprint node example.](https://github.com/jpdante/UE4-JoyConDriver/blob/master/Wiki/DisconnectJoyCon.png)

Closes the HID connection to the controller and de-initializes the entire controller.
### Input
* `Integer` Controller Index - Can be obtained using the structure [Joy Con Information](https://github.com/jpdante/UE4-JoyConDriver/wiki/Blueprint-Structures#joy-con-information)
### Output
* `Bool` Success - Returns true if executed successfully.

## Resume Joy Con Connection
![Blueprint node example.](https://github.com/jpdante/UE4-JoyConDriver/blob/master/Wiki/ResumeJoyConConnection.png)

Restarts the JoyCon thread since it is a `FRunnable` and is closed by Unreal when the game exits.
### Output
* `Bool` Success - Returns true if executed successfully.

## Get Attached Joy Cons
![Blueprint node example.](https://github.com/jpdante/UE4-JoyConDriver/blob/master/Wiki/GetAttachedJoyCons.png)

Gets all attached controllers.

## Get Connected Joy Cons
![Blueprint node example.](https://github.com/jpdante/UE4-JoyConDriver/blob/master/Wiki/GetConnectedJoyCons.png)

Gets all connected controllers.

## Get Joy Con Accelerometer
![Blueprint node example.](https://github.com/jpdante/UE4-JoyConDriver/blob/master/Wiki/GetJoyConAccelerometer.png)

Gets the accelerometer from the controller.

## Get Joy Con Gyroscope
![Blueprint node example.](https://github.com/jpdante/UE4-JoyConDriver/blob/master/Wiki/GetJoyConGyroscope.png)

Gets the gyroscope from the controller.

## Get Joy Con Vector
![Blueprint node example.](https://github.com/jpdante/UE4-JoyConDriver/blob/master/Wiki/GetJoyConVector.png)

Gets the IMU Vector from the controller.

## Re Center Joy Con
![Blueprint node example.](https://github.com/jpdante/UE4-JoyConDriver/blob/master/Wiki/ReCenterJoyCon.png)

Reset the controllers IMU position.

## Search for Joy Cons
![Blueprint node example.](https://github.com/jpdante/UE4-JoyConDriver/blob/master/Wiki/SearchForJoyCons.png)

Searches for all controllers connected to the system and returns their information.

## Set Joy Con Filter Coefficient
![Blueprint node example.](https://github.com/jpdante/UE4-JoyConDriver/blob/master/Wiki/SetJoyConFilterCoefficient.png)

Sets the filter coefficient of the controller.

## Set Joy Con Grip Mode
![Blueprint node example.](https://github.com/jpdante/UE4-JoyConDriver/blob/master/Wiki/SetJoyConGripMode.png)

Sets the mode of operation of the controller.
