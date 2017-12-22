# **Welcome to the Arduino-Serial-Connection-Unity-Plugin wiki!**
***



### What is the Arduino-Serial-Connection-Unity-Plugin?

The Arduino-Serial-Connection-Unity-Plugin is an open source plugin that allows the simple connection between an Arduino and the Unity game engine. It enables users to integrate physical/data applications with games and apps created in the Unity engine.

### Installation

To install the plugin to a unity project simply create a new folder in the unity assets folder called "Plugins". Then import the "Unity Arduino Plugin.ddl" , found in "Arduino - Unity Plugin/x64/Debug", into your plugins folder.

In order to use the plugin in a unity script place the following code at the start of the script. The included example unity project can also be used for installation guidance.

    [DllImport("Unity Arduino Plugin")]
    private static extern IntPtr Create ();

    [DllImport("Unity Arduino Plugin")]
    private static extern void Connectf (IntPtr pClassName, int i);

    [DllImport("Unity Arduino Plugin")]
    private static extern bool ConTest (IntPtr pClassName);

    [DllImport("Unity Arduino Plugin")]
    private static extern void TerminateConnection(IntPtr pClassName);

    [DllImport("Unity Arduino Plugin")]
    private static extern void WriteToSerial(IntPtr pClassName, string send);

    [DllImport("Unity Arduino Plugin", CharSet = CharSet.Ansi, CallingConvention = CallingConvention.StdCall)]
    [return: MarshalAs(UnmanagedType.BStr)]
    private static extern string ReadSerial(IntPtr pClassName);

    [DllImport("Unity Arduino Plugin")]
    private static extern void Identify(IntPtr pClassName);

    [DllImport("Unity Arduino Plugin")]
    private static extern void SetPin(IntPtr pObject, int pin, string inorout);

    [DllImport("Unity Arduino Plugin")]
    private static extern void ControlPin(IntPtr pObject, int pin, int level);

    [DllImport("Unity Arduino Plugin")]
    private static extern bool GetPinState(IntPtr pObject, int pin);


### Usage

**Adding a Third party Arduino device to work with the plugin**

The connect function may only work if you hold a genuine Arduino board, In order to check this:

1. Connect yoru Arduino to your computer
2. Open device manager
3. Expand "Ports (COM & LPT)"
4. Select your arduino device from the list
5. Right click on the device and select properties

![](picture/Untitled.png)

6. Click the "Details" tab
7. Check the value when the "Device description" is selected



**Arduino Sketch**

The included Arduino sketch is required to use a number of the functions from the plugin, you can also add your own code to this sketch to suit your needs

