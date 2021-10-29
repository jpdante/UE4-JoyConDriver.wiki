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
* [Set Joy Con Rumble](#set-joy-con-rumble)

## Attach Joy Con
```cpp
bool AttachJoyCon(int ControllerId, int GripIndex);
```

Initializes controller and starts sending commands to UE4.

## Connect Joy Con
```cpp
bool ConnectJoyCon(FJoyConInformation JoyConInformation, bool UseImu, bool UseLocalize, float Alpha, int& ControllerId);
```

Opens a HID connection to the controller via Bluetooth and initializes the controller parameters.

## Detach Joy Con
```cpp
bool DetachJoyCon(int ControllerId);
```

De-initialize control and stop sending commands to UE4.

## Disconnect Joy Con
```cpp
bool DisconnectJoyCon(int ControllerId);
```

Closes the HID connection to the controller and de-initializes the entire controller.

## Resume Joy Con Connection
```cpp
bool ResumeJoyConConnection();
```

Restarts the JoyCon thread since it is a `FRunnable` and is closed by Unreal when the game exits.

## Get Attached Joy Cons
```cpp
TArray<FJoyConInformation>* GetAttachedJoyCons();
```

Gets all attached controllers.

## Get Connected Joy Cons
```cpp
TArray<FJoyConInformation>* GetConnectedJoyCons();
```

Gets all connected controllers.

## Get Joy Con Accelerometer
```cpp
bool GetJoyConAccelerometer(int ControllerId, FVector& Out);
```

Gets the accelerometer from the controller.

## Get Joy Con Gyroscope
```cpp
bool GetJoyConGyroscope(int ControllerId, FVector& Out);
```

Gets the gyroscope from the controller.

## Get Joy Con Vector
```cpp
bool GetJoyConVector(int ControllerId, FRotator& Out);
```

Gets the IMU Vector from the controller.

## Re Center Joy Con
```cpp
bool ReCenterJoyCon(int ControllerId);
```

Reset the controllers IMU position.

## Search for Joy Cons
```cpp
TArray<FJoyConInformation>* SearchForJoyCons()
```

Searches for all controllers connected to the system and returns their information.

## Set Joy Con Filter Coefficient
```cpp
bool SetJoyConFilterCoefficient(int ControllerId, float Coefficient)
```

Sets the filter coefficient of the controller.

## Set Joy Con Grip Mode
```cpp
bool SetJoyConGripMode(int GripIndex, uint8 GripMode)
```

Sets the mode of operation of the controller.

## Set Joy Con Rumble
```cpp
bool SetJoyConRumble(int ControllerId, float LowFrequency, float HighFrequency, float Amplitude, int Time)
```

Send rumble data to the controller.