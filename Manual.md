# Description
The Trans-amp is a general purpose amplifier for playing with transducers of various kinds. The layout of the circuit provides flexibility for experimenting with different devices and settings and is intended to simplify the creation of new musical transduction instruments.

# Specifications
### A note on polarity: 
All screw terminal connection points use a square pad to indicate negative and a rounded pad to indicate positive. This can be difficult to see. Polarity is only critical on the power connection.
![polarity](https://github.com/user-attachments/assets/e8bc6900-f618-4822-a28e-8fe9bc6d5746)

## Power:
The TransAmp can accept a wide power supply range of 4V to 12V DC. When the board is populated with a 2.1mm DC power jack it is intended to be used with a standard guitar power supply; 9V Center negative, but it can be used with any center negative power supply within the supply range. There is no polarity protection on the TransAmp. Using the incorrect polarity may damage the electronics. 
It is also possible to power the TransAmp using a 9V battery. Please see the [battery power option](#battery-power) section. 
## Gain:
The TransAmp has a configurable gain of between 20 and 200. See [Gain](#gain-1) in the Options section for more.
## Inputs:
The TransAmp can accept many different input sources. It has been tested with the following:
* Piezo Discs
* Single coil guitar pickups
* line level inputs (you may want to use lower gain levels to avoid distortion)
* dynamic transducers or speakers (i.e. transducer/exciter as dynamic contact microphone)
## Output Impedance:
The TransAmp can drive a speaker or transducer from 4 to 32 Ohms. It is not intended to drive piezo elements and may produce no sound when used this way. The TransAmp allows for an optional modification to allow for a +4 dBu line level output for integration with additional audio processing devices.

Nominal level | Nominal level, VRMS | Peak amplitude, VPK | Peak-to-peak amplitude, VPP
-- | -- | -- | --
+4 dBu | 1.228 | 1.736 | 3.472
  |   |   |  

# Basic Assembly
Most likely, your TransAmp kit will come partially assembled, populated with all surface mount components and possibly some connectors. 

v1 - provided to attendees of the Musical Transduction Workshop [@Indexical](https://www.indexical.org/) Santa Cruz on Feb 28, 2026.

<img width="1080" alt="transAmp-labels" src="https://github.com/user-attachments/assets/0c77e573-3256-4c0e-ac9c-e28df4dbf493" />

v1 is prepared to make it easy to get started with the basic elements needed to play with transducer feedback. 

Specifications

* Power: 4V-12V Center negative (Guitar pedal power supply; 9V center negative recommended)
* Gain: 200
* Included exciter: [Tectonic 13mm 2W 8 Ohm TEAX13C02-8/RH](https://www.parts-express.com/Tectonic-TEAX13C02-8-RH-13mm-Exciter-8-Ohms-297-214?quantity=1)
* Volume/LPF control pot: 10kOhm linear (direction is reversed. counter-clockwise for volume down.)

Possible Modifications
* **Easy**
  * Alternate Input/Output Devices - try different sized input piezos, different sized output exciters, speaker outputs, guitar pickup input, exciter as input, etc. Experiment!
  * [Battery Power](#battery-power)
  * Gain change to 20: Gain is set to 200 by default. To change to 20 you will need a pair small wire cutters or a soldering iron. Remove the Gain jumper on the back of the board to change Gain from 200 to 20. 
![gain mod](https://github.com/user-attachments/assets/46299d7e-1cdb-4ad1-a3ff-51ae2f339dc8)
  * LPF to volume only conversion: To remove the Low Pass Filter from the Volume Control. Remove Capacitor labeled C7 by cutting or soldering. The two pads of C7 should be unconnected.
* **Medium**
  * Gain change: Gain is set to 200 by default. Gain can be set to anywhere between 20 and 200 by adding a resistor across the Gain jumper. This will require soldering. See the table in the [Gain](#gain) option.
  * 1/4" input/output: You can make a simple mono 1/4" input or output adapter that can be inserted into the screw terminals for simple connect/disconnect or extension using a 1/4" jack and two lengths of wire (24ga or 22ga recommended). 
![quarter-input](https://github.com/user-attachments/assets/c50e3835-a31c-4bb3-8bd9-bef3d279fa70)
* **Advanced**
  * Offboard volume control: To 
  * Low Pass Filter range change: to change the range of the Low Pass Filter you will need to remove the capacitor labeled C7 and replace it with a different value. A component calculator is linked in the [LPF Option](#low-pass-filter) section for determining appropriate component selection. Use of a non-polarized ceramic capacitor is recommended.

 
# Options
## Offboard Connectors
Through hole solder points are provided to allow you to locate some components off the circuit board for use inside an enclosure for instance. Power, Audio In, Audio Out, and the Input Volume/LPF pot may be easily located offboard. For the most flexibility I recommending using screw terminals for all of these connections. Soldering wire leads for permanent installation is a good idea.

## Screw terminals:
Screw terminals may be used for Power, Audio in, and Audio Out. An elongated hole has been provided to allow for the inconsistent sizing of less expensive screw terminal options. These holes should allow use of terminals with slightly less that 0.1" spacing up to 0.13" spacing.

## Power Options:
The LM386 amplifier has a wide operating power range of 4-12 Volts. The PCB was designed to be used with guitar pedal style 9V, center negative power supplies and the DC power Jack is wired this way. You may also use screw terminals or an offboard power connector to change the polarity or connector type as you need.

## Battery Power
The TransAmp may be powered by a 9V battery. Parts needed:
* 9V battery clip or battery clip to 
* 9V battery (alkaline or rechargable lipo)
* screw terminal 2.1mm DC Jack (optional as needed) (https://www.adafruit.com/product/369)

9V battery clip may be soldered to the power connection points, attached using screw terminals, or you can use a screw terminal 2.1mm DC jack depending of which options you have on your TransAmp.

WARNING: make sure you are following the correct battery polarity, black/negative. red/positive. Screw terminal DC plugs are often center positive. If you are unsure, use a multimeter continuity tester to be sure. Prebuilt 9V battery clip to 2.1mm DC power plug devices exist but may be center positive. I recommend making your own so you can be sure of the polarity.

## Gain
Gain allows for the amplifier gain to be adjusted between 20x and 200x. An additional pot may be connected offboard between these two points to allow for variable gain as well.

| Gain Amount | Resistance
|---------------|---------------|
20  | No Connection
50  | 1.2k Ohm resistor
200 | 0 Ohm jumper

## Bass Boost
Not yet Implemented

## Audio Input
Two audio input connector options are provided. The larger of the two supports screw terminals or standard 0.1" (2.54mm) pin headers for connecting your various inputs. The second, smaller connections support 2mm spacing headers which were intended to be used in devices like the [GraphTech Ghost piezo pickups]("https://graphtech.com/pages/ghost-pickup-systems). Unfortunately these were found to not work with this circuit.
The following devices have been tested as inputs:
* Piezo discs 
* Single coil guitar pickups
* Line level inputs??
* Guitar level inputs

## Input Volume control
The Volume Control uses a 10k Ohm pot to reduce the input volume of the audio signal. This can be located on board with a 9mm pot, offboard for enclosure or panel mounting, or the volume control may be bypasses by bridging the indicated pins of the potentiometer footprint.

## Output Volume Control 
Resistors R4 and R5 make up an optional output volume control voltage divider. This could be useful for outputting to addition electronics like FX or a mixer. The direct output is intended to drive a speaker directly. If you want to use the Trans-Amp as a preamp the output volume control needs to be used. For direct output solder a jumper across R4. Either of the output volume resistors can be offboard located pots for a variable output volume. 

## Low Pass Filter
The Volume Control can be modified to become a single order Low Pass Filter with the addition of a single non-polarized capacitor at C7. The recommended value is 100nF(0.1uF) which provides a cutoff frequency range of just under 16kHz to about 160Hz at the other end. Feel free to experiment with this value. There is a good [RC calculator](https://www.digikey.com/en/resources/conversion-calculators/conversion-calculator-low-pass-and-high-pass-filter) This is similar to a guitar tone knob in functionality.  

## Board to Board Connections
In certain configurations you may want to use multiple boards. To simplify power sharing power pads are located at the edges of the board. These can be soldered to provide power to multiple boards and act as a mechanical connection. If you are not using them I recommend covering them with a dab of nail polish to prevent short circuits

## Mounting Holes
Two(2) M3 mounting holes are provided. They are located at the opposing corners of a 10 x 40 mm rectangle.