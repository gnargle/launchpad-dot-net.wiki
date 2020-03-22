### connect
Use this function to connect with the Launchpad   
**Parameters:**  
 None  

**Returns**   
 boolean: If connection was successfull or not

**How to use:**  
`Interface lint = new Interface();`   
`lint.connect( Interface.getConnectedLaunchpads()[0] ); //Connects with your Launchpad`
____
### disconnect
Use this function to disconnect with the Launchpad   
**Parameters:**  
 None  

**Returns**   
  Nothing  

**How to use:**  
`lint.disconnect( Interface.getConnectedLaunchpads()[0] ); //Disconnects with your Launchpad`
____
### massUpdateLEDs
Sets a list of x and y coords to the specified lighting type. Dependent on what lighting type is selected, this can work one of a number of different ways.
**Parameters**
 xs: List of x coordinates.
 ys: List of y coordinates.
 velo: Either the velocity index to light the pad, or the R value in RGB mode.
 mode: LightingMode enum that dictates how to light the coords. Possible values are Set, Flash, Pulse and RGB.
 velo2: Either the velocity index to flash the pad to in Flash mode, or the G value in RGB mode. Ignored otherwise.
 velo3: B value in RGB mode, ignored otherwise.

**Returns**   
  Nothing  

**How to use:**  
`lint.massUpdateLEDs(new List<int>() { 0, 1 }, new List<int>() { 0, 1 }, 127); //Sets the LED at positions X=0;Y=0, X=1;Y=1 to orange.`

`lint.massUpdateLEDs(new List<int>() { 0, 1 }, new List<int>() { 0, 1 }, 127, LightingMode.Flash, 0); //Sets the LED at positions X=0;Y=0, X=1;Y=1 to flash between orange and off.`

`lint.massUpdateLEDs(new List<int>() { 0, 1 }, new List<int>() { 0, 1 }, 127, LightingMode.Pulse); //Sets the LED at positions X=0;Y=0, X=1;Y=1 to pulse.`

`lint.massUpdateLEDs(new List<int>() { 0, 1 }, new List<int>() { 0, 1 }, 127, LightingMode.RGB, 0, 0); //Sets the LED at positions X=0;Y=0, X=1;Y=1 to bright red.`

**Notes**
The 3 modes light the LEDs in different ways. Set is a solid colour, Flash switches between two colours at the midi clock speed (default 120bpm. Use the SetClock method to change the BPM), Pulse pulses the set colour along a set of brightnesses, and RGB allows full value control of the 3 RGB leds within one pad. The acceptable values for RGB are between 0 and 127, inclusive.
____
### massUpdateLEDsRectangle
As above, but for lighting a rectangular area specifically.
**Parameters**
 startX: The X coordinate for the start   
 startY: The Y coordinate for the start   
 endX: The X coordinate for the end   
 endY: The Y coordinate for the end   
 velo: Either the velocity index to light the pad, or the R value in RGB mode.
 mode: LightingMode enum that dictates how to light the coords. Possible values are Set, Flash, Pulse and RGB.
 velo2: Either the velocity index to flash the pad to in Flash mode, or the G value in RGB mode. Ignored otherwise.
 velo3: B value in RGB mode, ignored otherwise.

**Returns**   
  Nothing  

**How to use:**  
`lint.fillLEDs(2, 2, 5, 5, 50); //Creates a purple rectangle from 2;2 to 5;5`

`lint.fillLEDs(2, 2, 5, 5, 50, LightingMode.Flash, 127); //Creates a flashing orange and purple rectangle from 2;2 to 5;5`

`lint.fillLEDs(2, 2, 5, 5, 50, LightingMode.Pulse); //Creates a pulsing purple rectangle from 2;2 to 5;5`

`lint.fillLEDs(2, 2, 5, 5, 127, LightingMode.RGB, 0, 0); //Creates a bright red rectangle from 2;2 to 5;5`
____
### setLED
This function can be used to set the color of a specific LED.   
**Parameters:**  
 x: The X coordinate of the LED   
 y: The Y coordinate of the LED   
 velo: The velocity index for the color (see programmers manual of your launchpad)   

**Returns**   
  Nothing  

**How to use:**  
`lint.setLED(5, 5, 127); //Sets the LED at position X=5;Y=5 to orange.`
___
### fillLEDs
With this function you can fill a rectangle by giving start and end coordinates.   
**Parameters:**  
 startX: The X coordinate for the start   
 startY: The Y coordinate for the start   
 endX: The X coordinate for the end   
 endY: The Y coordinate for the end   
 velo: The velocity index for the color   

**Returns**   
  Nothing  

**How to use:**  
`lint.fillLEDs(2, 2, 5, 5, 50); //Creates a purple rectangle from 2;2 to 5;5`
___
### clearAllLEDs
Clears all LEDs.   
**Parameters:**  
 None

**Returns**   
  Nothing

**How to use:**  
`lint.clearAllLEDs(); //Clears all LEDs (same as putting their velocity to zero.)`
___
### ledToMidiNote
Returns the note on the piano which is equilavent to the LED you input.  
**Parameters:**  
 x: LEDs X coordinate  
 y: LEDs Y coordinate   

**Returns**   
 Midi.Pitch: The Note   

**How to use:**  
`Midi.Pitch myNote = lint.ledToMidiNote(5, 2); //Returns the equilavent note`
___
### midiNoteToLED
Returns the note on the piano which is equilavent to the LED you input.  
**Parameters:**  
 p: The note to convert *(Midi.Pitch type!)*

**Returns**     
 integer array: The coordinates, Index 0 is X, Index 1 is Y coordinate.

**How to use:**  
`int[] myLED = lint.midiNoteToLed(Midi.Pitch.A5); //Returns the equilavent led coordinates for the tone A5`
___
### setClock
Sets the Launchpad's internal clock to beat at the BPM you specify.
**Parameters:**
 bpm: Desired BPM. Launchpads support between 40 and 240 BPM.

**How to use:**
`lint.setClock(160); //sets launchpad lighting clcok to sync to 160 BPM