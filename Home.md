# **Welcome to the Arduino-Serial-Connection-Unity-Plugin wiki!**
***


## What is the Arduino-Serial-Connection-Unity-Plugin?

The Arduino-Serial-Connection-Unity-Plugin is an open source plugin that allows the simple connection between an Arduino and the Unity game engine. It enables users to integrate physical/data applications with games and apps created in the Unity engine.


***

## Installation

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


***

## Adding a Third party Arduino device to work with the plugin

The connect function may only work if you hold a genuine Arduino board, In order to check this:

1. Connect yoru Arduino to your computer
2. Open device manager
3. Expand "Ports (COM & LPT)"
4. Select your arduino device from the list
5. Right click on the device and select properties

![](https://github.com/Crumblypirate/picture/blob/master/Untitled.png)

6. Click the "Details" tab
7. Check the value when the "Device description" is selected

![](https://github.com/Crumblypirate/picture/blob/master/port.jpg)

If the Vlaue field does not contain the word Arduino, you will have to open the included dll source and find the 
"SearchForArduino()" function and add the device description of your device in the following code:

`//search description for arduino name or CH340 (Arduino NANO) **Add to when more descriptions can be identified**
if ((portDesc.find("Arduino") != std::string::npos) || (portDesc.find("CH340") != std::string::npos))`

Simply add the following before the last ).

`|| (portDesc.find("NAME FROM YOUR DEVICE DESCRIPTION") != std::string::npos)`

**REBUILD THE SOLUTION AND CONTINUE TO THE INSTALLATION**


***

##  Usage

**Arduino Sketch**

The included Arduino sketch is required to use a number of the functions from the plugin, you can also add your own code to this sketch to suit your needs.


## Documentation

Examples of all functions in use can be seen in the included example Unity project

### **Create()**

The create function requires an "IntPtr" and takes no arguments, it basically creates a new instance of the plugin to allow the use of multiple devices in the same script.

**Example:**

`    //declare intger pointers to use as a reference for each com port connection.
    IntPtr com, com2;

    void Start () {

        //call create and assign to each intger pointer, creates a new instance of the class, esentially a new serial port 
        //connection
        com = Create();
        com2 = Create();
    }`


### **Connectf (IntPtr pClassName, int i)**

The connectf function scans through all COM devices connected to the computer and attempts to connect with any Arduino device that is found.

The parameters it requires are the instance of the plugin class, as setup up with connect, and an integer starting at 1 and incriminating by 1 depending how many Arduino devices you have connected.

**Example:**

` void Start () {

        //call create and assign to each intger pointer, creates a new instance of the class, esentially a new serial port 
        //connection
        com = Create();
        com2 = Create();
	
        //connect requires the instance of the class and an intger to be assigned to it, HAS TO BE 1, 2, 3, 4, ECT 
        //DEPENDING ON HOW MANY ARDUINOS ARE CONNECTED. A connection will then be attempted with all arduinos connected to 
        //the computer
        Connectf(com, 1);
        Connectf(com2, 2);

    }`

### **ConTest (IntPtr pClassName)**

The ConTest function is a basic connection test, providing that you have the included Arduino sketch uploaded to your
device calling the ConTest function will return true or false depending if the device is successfully connected or not.

This function returns as a Boolean and only requires the reference to the desired device that was previously set up using the Create() and Connectf functions.

**Example:**

    `IntPtr com, com2;
     bool meh = false;

    void Start () {

        com = Create();
        com2 = Create();
	
        Connectf(com, 1);
        Connectf(com2, 2);

    }
    	
	// Update is called once per frame
	void Update () {

	   if (Input.GetKeyDown (KeyCode.O)) {

            //test connection requires the reference to the desired serial connection and will return true or false 
            //depending if the arduino is connected or not
            meh = ConTest (com);
            Debug.Log(meh);

            meh = ConTest (com2);
            Debug.Log(meh);

        }
    }`


### **TerminateConnection(IntPtr pClassName)**

The TerminateConnection function simply ends the connect with the targeted Arduino.

The function requires the reference to the desired device that was previously set up using the Create() and Connectf functions.

**Example:**

    `IntPtr com, com2;

    void Start () {

        com = Create();
        com2 = Create();
	
        Connectf(com, 1);
        Connectf(com2, 2);

    }
   
	void Update () {

	if (Input.GetKeyDown (KeyCode.C)) {

           //terminate connection requires the reference to the serial connection desired and will close that connection
            TerminateConnection(com);
            TerminateConnection(com2);

        }
     }`


### **WriteToSerial(IntPtr pClassName, string send)**

The WriteToSerial function will write any string that is given to it. In order for the Arduino to read the string the included sketch should be uploaded to the Arduino or the read code copied to your own sketch. Additionally, you will need to create your own function in the commented area in the Arduino sketch to create a action that triggers when something is received.

The function requires the reference to the desired device that was previously set up using the Create() and Connectf functions and a string that will be written to the serial port.


**Example:**

   `IntPtr com, com2;
    void Start () {

        com = Create();
        com2 = Create();
	
        Connectf(com, 1);
        Connectf(com2, 2);

    }

	void Update () {

	if (Input.GetKeyDown (KeyCode.D)) {

        //write to serial will requires reference to the serial connection and takes a string argumnet which will be 
        //written to the serial connection

	WriteToSerial (com, "1");

	}

        if (Input.GetKeyDown(KeyCode.X))
        {
         //write to serial will requires reference to the serial connection and takes a string argumnet which will be 
         //written to the serial connection

         WriteToSerial(com2, "MEH");

        }
}`



**Arduino Sketch Example:**

`void loop() {

//make sure serial port is avlaiable and read from serial
if(Serial.available() > 0)
{
String inc = Serial.readString();
Serial.flush();

//Add code here for read in stuff

if(inc == "Somefunction")
{

somefunction();

}

}

//do other loop stuff

}`


### **ReadSerial(IntPtr pClassName)**

ReadSerial allows the Unity to receive data written to the serial port by the Arduino as a string. This function requires you to edit the Arduino sketch in order to write data to the serial port using  `Serial.Write() `.

The function requires the reference to the desired device that was previously set up using the Create() and Connectf functions.

**Example:**

    `IntPtr com, com2;
     string reading;

    void Start () {

        com = Create();
        com2 = Create();
	
        Connectf(com, 1);
        Connectf(com2, 2);

    }
    
	
	// Update is called once per frame
	void Update () {

        if (Input.GetKeyDown (KeyCode.K)) {

            //readserial requires reference to the serial connection will read the most recent line in the serial 
            //connection
            reading = ReadSerial(com);
            Debug.Log(reading);

	}
}`


### **Identify(IntPtr pClassName)**

The Identify function is a basic connection test, providing that you have the included Arduino sketch uploaded to your
device calling the ConTest function will cause the LED on the device to periodically blink. This allows the easy identification of which board you are interacting with after using the Create() and Connectf functions.

This function only requires the reference to the desired device that was previously set up using the Create() and Connectf functions.

**Example:**

   `IntPtr com, com2;

    void Start () {

        com = Create();
        com2 = Create();
	
        Connectf(com, 1);
        Connectf(com2, 2);

    }
   
	void Update () {

        if (Input.GetKeyDown(KeyCode.V))
        {

            //identify requires reference to the serial connection , providing user is using specified arduino sketch, 
            //will send a send a string to arduino making the onboard LED blink
            //main used to identify which arduino the user is targeting after assiging com,1 /com,2 ect, 
            //ONLY WORKS IF USING INCLUDED ARDUINO SKETCH

            Identify(com);

        }
}`

### **SetPin(IntPtr pObject, int pin, string inorout)**

The SetPin function requires the included Arduino sketch to be uploaded to your device.

This function will set a specific pin on the targeted Arduino to Input or Output. without the need to edit the Arduino Sketch.

It requires the reference to the desired device that was previously set up using the Create() and Connectf functions.
A integer number corresponding to the number of a pin on the Arduino board and a string being either "input" or "output".

**Example:**

    `IntPtr com, com2;

    void Start () {

        com = Create();
        com2 = Create();
	
        Connectf(com, 1);
        Connectf(com2, 2);

    }
    
	void Update () {

        if (Input.GetKeyDown(KeyCode.L))
        {
            //setpin, requires reference to the serial connection, an integer value representing the pin number and a 
            //string value representing if the pin is an input or an output,
            //this sets the pin mode in the arduino sketch and should ideally be used before control pin to avoid frying 
            //boards
            //ONLY WORKS IF USING INCLUDED ARDUINO SKETCH

            SetPin(com, 3, "output");

        }
}`

### **ControlPin(IntPtr pObject, int pin, int level)**

The ControlPin function requires the included Arduino sketch to be uploaded to your device.

This function will set a specific pin on the targeted Arduino to High or LOW essentially turning the pin and connected electronics on or off without the need to edit the Arduino Sketch.

It requires the reference to the desired device that was previously set up using the Create() and Connectf functions.
A integer value corresponding to the number of a pin or the Arduino board and an integer value representing on or off, which should be 0 or 1.

**Example:**

   `IntPtr com, com2;

    void Start () {

        com = Create();
	
        Connectf(com, 1);

    }

	void Update () {

        if (Input.GetKeyDown(KeyCode.E))
        {
            //control pin, requires reference to the serial connection, and 2 intger values, the 1st represents the 
            //digital pin number on the arduino board the 2nd value should be 0 or 1 this
            //represents a high or low setting for that pin

            ControlPin(com, 3, 0);
        }
}`


### **GetPinState(IntPtr pObject, int pin)**

The GetPinState function requires the included Arduino sketch to be uploaded to your device.

The function returns a Boolean value depending on the state of the pin passed to it.

It requires the reference to the desired device that was previously set up using the Create() and Connectf functions and an integer value corresponding to the number of a pin or the Arduino board.

**Example:**

    `bool gh = false;
    IntPtr com, com2;

    void Start () {

        com = Create();
        com2 = Create();
	
        Connectf(com, 1);
        Connectf(com2, 2);

    }
    
	void Update () {

	       if (Input.GetKeyDown(KeyCode.A))
	       {
               //get pin state, requires reference to the serial connection, and an intger value which will return true or 
               //false depending on the current state of the declared pin
               //e.g. if pin is HIGH (being used), return true if pin is LOW (not used) return false.
               //ONLY WORKS IF USING INCLUDED ARDUINO SKETCH

                gh = GetPinState(com, 3);
		Debug.Log ("PINSTATE" + gh);

		}
    }`


## License

MIT License

Copyright (c) 2017 Alex Chapman

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE. 

