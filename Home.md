The GPRS/GSM Shield provides you a way to use the GSM cell phone network to receive data from a remote location.The shield allows you to achieve this via any of the three methods:
Short Message Service

Audio

GPRS Service

The GPRS/GSM Shield is compatible with all boards which have the same form factor (and pinout) as a standard Arduino Board.The GPRS/GSM Shield is configured and controlled via its UART using simple AT commands.Based on the SIM900 module from SIMCOM,it is like a cell phone.Besides the communications features,the GPRS/GSM Shield has 6 GPIOs,2PWMs and an ADC.

![1](https://www.elecrow.com/wiki/images/thumb/6/66/GPRS_shield_v1.0.jpg/500px-GPRS_shield_v1.0.jpg)

Features:

Quad-Band 850 / 900/ 1800 / 1900 MHz - would work on GSM networks in all countries across the world.

GPRS multi-slot class 10/8

GPRS mobile station class B

Compliant to GSM phase 2/2+

Class 4 (2 W @ 850 / 900 MHz)

Class 1 (1 W @ 1800 / 1900MHz)

Control via AT commands - Standard Commands: GSM 07.07 & 07.05 | Enhanced Commands: SIMCOM AT Commands.

Short Message Service - so that you can send and receive small amounts of data over the network (ASCII or raw 
hexadecimal).

Embedded TCP/UDP stack - allows you to upload data to a web server.

RTC supported.

Selectable serial port.

2 in 1 headsetjack

Low power consumption - 1.5mA(sleep mode)

Industrial Temperature Range - -40ÃÂ°C to +85 ÃÂ°C

Application Ideas

M2M (Machine 2 Machine) Applicatoions - To transfer control data using SMS or GPRS between two machines located at two different factories.

Remote control of appliances - Send SMS while you are at your office to turn on or off your washing machine at home.

Remote Weather station or a Wireless Sensor Network - Mate it with [Crowduino v1.0|Crowduino v1.0] and create a sensor node capable of transferring sensor data (like from a weather station - temperature, humidity etc.) to a web server (like pachube.com).

Vehicle Tracking System - Couple the GPRS Shield with an Arduino and GPS module and install it in your car and publish your location live on the internet. Can be used as a automotive burglar alarm.

Cautions:

Make sure your SIM card is unlocked.

The product is provided as is without an insulating enclosure.Please observe ESD precautions specially in dry (low 
humidity) weather.

The factory default setting for the GPRS Shield UART is 19200 bps 8-N-1.(Can be changed using AT commands).

Specifications:

Voltage(v)  min:4.8 ,max:5.2 ,typical:5.0.

Current(mA)  max:450, typical:50.

Dimension(with antenna)：110X58X19 mm.

Net Weight：47±2 g.

Interface Function:

![2](https://www.elecrow.com/wiki/images/thumb/c/c5/GPRS_Shield_interface.png/600px-GPRS_Shield_interface.png)

Power select-select the power supply for GPRS shield(external power or 5vof arduino).

Power jack-connected to external antenna.

Antenna interface-connected to external antenna.

Serial port select-select either software serial port or hareware serial port to be connected to GPRS Shield.

Hardware Serial - D0/D1 of Arduino/Crowduino/Seeeduino

Software serial - D7/D8 of Arduino/Crowduino/Seeeduino only

Status LED - tell whether the power of SIM900 is on

Net light - tell the status about SIM900 linking to the net

UART of SIM900 - UART pins breakout of SIM900

Microphone - to answer the phone call

Speaker - to answer the phone call

GPIO,PWM and ADC of SIM900 - GPIO,PWM and ADC pins breakout of SIM900

Power key - power up and down for SIM900

Pins usage on Arduino:

D0 - Unused if you select hardware serial port to communicate with GPRS Shield

D1 - Unused if you select hardware serial port to communicate with GPRS Shield

D2 - Unused

D3 - Unused

D4 - Unused

D5 - Unused

D6 - Unused

D7 - Used if you select software serial port to communicate with GPRS Shield

D8 - Used if you select software serial port to communicate with GPRS Shield

D9 - Used for software control the power up or down of the SIM900

D10 - Unused

D11 - Unused

D12 - Unused

D13 - Unused

D14(A0) - Unused

D15(A1) - Unused

D16(A2) - Unused

D17(A3) - Unused

D18(A4) - Unused

D19(A5) - Unused


Light Status:

LED	                         Status	                    Function

Power-on indicator(Green)       Off                        Power of GPRS Shield is off
                                On	                   Power of GPRS Shield is on

Status Indicator(Red)	        Off	                   Power off

                                On	                   Power on
Net indicator(Green)	        Off	                   SIM900 is not working
                               64ms On/800ms Off	   SIM900 does not find the network
                               64ms On/3000ms Off	   SIM900 finds the network
                               64ms On/300ms Off	   GPRS communication

Usage:

Hardware installation
Insert an unlocked SIM card to SIM Card Holder - 6 Pin Holder for SIM Cards. Both 1.8 volts and 3.0 volts SIM Cards are supported by SIM900 - the SIM card voltage type is automatically detected.

![3](https://www.elecrow.com/wiki/images/thumb/f/fc/Inserting_the_SIM_Card_into_the_holder1.jpg/200px-
Inserting_the_SIM_Card_into_the_holder1.jpg)

![4](https://www.elecrow.com/wiki/images/thumb/c/c8/Inserting_the_SIM_Card_into_the_holder2.jpg/200px-Inserting_the_SIM_Card_into_the_holder2.jpg)

Make sure the antenna pad buckled properly - A miniature coaxial RF connector is present on the GPRS Shield board to connect with a GSM Antenna. The connector present on the GPRS Shield is called a U.FL connecto. The GSM Antenna supplied with the GPRS Shield has an SMA connector (and not an RP-SMA connector) on it. A patch cord is also supplied with the GPRS Shield to interface the antenna to the board. The connection topology is shown in the diagram below:

![5](https://www.elecrow.com/wiki/images/thumb/5/50/The_antenna_pad.jpg/400px-The_antenna_pad.jpg)

Antenna pad properly buckled

Assemble the GSM antenna

![6](https://www.elecrow.com/wiki/images/thumb/b/b3/Assemble_GSM_antenna.jpg/400px-Assemble_GSM_antenna.jpg)

Power supply for GPRS shield - Select power source with the switch on board, you can select the 5V power supply from arduino or exteral power.Select the 5V source from Arduino as the following picture:

![7](https://www.elecrow.com/wiki/images/thumb/d/d6/GPRS_select_5v_of_arduino.jpg/400px-GPRS_select_5v_of_arduino.jpg)

Turn on the GPRS shield--There is two ways to turn on the GPRS Shield.
1. Turn on through Hardware. Press the the 'POWERKEY' for few seconds until Power-on indicator(Green) is on.

![8](https://www.elecrow.com/wiki/images/thumb/9/9c/GPRS_PowerKEY.jpg/400px-GPRS_PowerKEY.jpg)

2. Turn on through Software. If the JP is soldered,run the following code, the GPRS will POWER on or POWER off.

void power_ON_Down()

pinMode(9, OUTPUT); 
digitalWrite(9,LOW);
delay(1000);
digitalWrite(9,HIGH);
delay(2000);
digitalWrite(9,LOW);
delay(3000);

Serial Port(UART) Communication
The GPRS Shield is used UART protocol to communicate with an Arduino/Arduino clone; Users can use jumpers to connect (RX,TX) of the shield to either Software Serial(D8,D7) or Hardware Serial(D1,D0) of the Arduino.Detailed information is showed as the following picture:

![9](https://www.elecrow.com/wiki/images/5/55/Coms.jpg)

Selectalbe GPRS Shield Communication Port

Note:
Users can use "AT+IPR=?" command to see supported baudrate, it will response a list of supported baudrate.
Users can use "AT+IPR=x"("x" is value of supported baudrate) to set a fixed baud rate and save the configuration to non-volatile flash memory.
When users select Software Serial to communicate, SoftwareSerial Library library should be install in arduino's libraries.
Plug to Arduino UNO R3 - The GPRS Shield, like any other well designed shield, is stackable as shown in the photo below.

![10](https://www.elecrow.com/wiki/images/thumb/a/a7/Plug_GPRS_to_arduino.jpg/400px-Plug_GPRS_to_arduino.jpg)

GPRS Shield + Arduino UNO R3

Power Down the GPRS Shield
The GPRS Shield can be turned off by following ways:
1, Normal power down procedure: Turn off the GPRS shield by using Hardware Triger; Press the ON/OFF Button about two seconds.
magic mesh The power down scenarios illustrates as following figure:

![11](https://www.elecrow.com/wiki/images/7/79/ONd.jpg)

Figure of Timing of turning off GPRS Shield using Hardware Triger

2, Normal power down procedure: If JP is soldered, then give Digital Pin 9 of the Arduino(act as Software Triger) a Turn off Impulse can turn off the GPRS Shield. The power down scenarios illustrates as following figure:

![12](https://www.elecrow.com/wiki/images/1/1a/Pwrd.jpg)

Figure of Timing of turning off GPRS Shield using Software Triger
The following code is power down subroutine for Arduino if using software triger:
void powerDown()
{
pinMode(9, OUTPUT); 
digitalWrite(9,LOW);
delay(1000);
digitalWrite(9,HIGH);
delay(2000);
digitalWrite(9,LOW);
delay(3000);
}

3, Normal power down procedure: Turn off the GPRS shield by sending AT command "AT+CPOWD=1" to SIM900 module.
When GPRS Shield power dowm in Normal power down procedure, the procedure lets the SIM900 log off from the network and allows the software to enter into a secure state and save data before completely disconnecting the power supply. Before the completion of the power down procedure the SIM900 will send out result code:
NORMAL POWER DOWN
4, Over-voltage or Under-voltage Automatic Power Down: SIM900 will constantly monitor the voltage applied on the VBAT.
①If the voltage ≤ 3.3V, the following URC will be presented:
UNDER-VOLTAGE WARNNING
②If the voltage ≥ 4.7V, the following URC will be presented:
OVER-VOLTAGE WARNNING
③The uncritical voltage range is 3.2V to 4.8V. If the voltage > 4.8V or < 3.2V, SIM900 will be automatic power down soon. If the voltage < 3.2V, the following URC will be presented:
UNDER-VOLTAGE POWER DOWN
④If the voltage > 4.8V, the following URC will be presented:
OVER-VOLTAGE POWER DOWN
5, Over-temperature or Under-temperature Automatic Power Down: SIM900 will constantly monitor the temperature of the module.
①If the temperature > 80℃, the following URC will be presented:
+CMTE:1
②If the temperature < -30℃, the following URC will be presented:
+CMTE:-1
③The uncritical temperature range is -40℃ to +85℃. If the temperature > +85℃ or < -40℃, the module will be automatic power down soon. If the temperature > +85℃, the following URC will be presented:
+CMTE:2
④If the temperature < -40℃, the following URC will be presented:
+CMTE:-2
When the GPRS Shield encounters POWER DOWN scenario, the AT commands can not be executed. The SIM900 logs off from network and enters the POWER DOWN mode, only the RTC is still active. POWER DOWN can also be indicated by STATUS LED(Blue), which is off in this mode.
Note:
To monitor the temperature, users can use the “AT+CMTE” command to read the temperature when GPRS Shield is powered on.
To monitor the supply voltage, users can use the “AT+CBC” command which includes a parameter: voltage value(in mV) when GPRS Shield is powered on.

Upload Sketch to Arduino
600px
Data Stream among Computer, Arduino and GPRS Shield
The following sketch configures Arduino/Arduino clone as serial link between PC and the GPRS Shield(Jumpers on SWserial side). PC would need a serial terminal software to communicate with it - Window's built-in HyperTerminal, Arduino IDE's Serial Monitor, Serial Terminals(sscom32) or Bray++ Terminal.
After uploading the sketch to the Arduino board, press the ON/OFF button on the GPRS Shield to turn it on; Now you can see what you get on the serial terminal and the status of the three indicator LEDs, then communicate with your Shield.

//Serial Relay - Arduino will patch a 
//serial link between the computer and the GPRS Shield
//at 19200 bps 8-N-1
//Computer is connected to Hardware UART
//GPRS Shield is connected to the Software UART 

#include <SoftwareSerial.h>

SoftwareSerial GSMSerial(7, 8);

void setup()
{
GSMSerial.begin(19200);               // the GPRS/GSM baud rate   
Serial.begin(19200);                 // the GPRS/GSM baud rate   
}

void loop()
{
if(Serial.available())

GSMSerial.print((char)Serial.read());

else  if(GSMSerial.available())

Serial.print((char)GSMSerial.read());
}

Note:
The "AT" or "at" prefix must be set at the beginning of each Command line. To terminate a Command line enter <CR>.
Examples
Sending SMS: using Software UART

#include <SoftwareSerial.h>

SoftwareSerial mySerial(7, 8);

void setup()
{
mySerial.begin(19200);  //Default serial port setting for the GPRS modem is 19200bps 8-N-1
mySerial.print("\r");
delay(1000);                    //Wait for a second while the modem sends an "OK"
mySerial.print("AT+CMGF=1\r");    //Because we want to send the SMS in text mode
delay(1000);

//mySerial.print("AT+CSCA=\"+919032055002\"\r");  //Setting for the SMS Message center number,  
//delay(1000);                                  //uncomment only if required and replace with
//the message center number obtained from
//your GSM service provider.
//Note that when specifying a tring of characters
// " is entered as \"

mySerial.print("AT+CMGS=\"+9184460xxxx\"\r");    //Start accepting the text for the message
//to be sent to the number specified.
//Replace this number with the target mobile number.
delay(1000);
mySerial.print("Hello,Elecrow!\r");   //The text for the message
delay(1000);
mySerial.write(0x1A);  //Equivalent to sending Ctrl+Z 
}

void loop()
{
//We just want to send the SMS only once, so there is nothing in this loop.
//If we put the code for SMS here, it will be sent again and again and cost us a lot.
}

Making a call: using Software UART

#include <SoftwareSerial.h>

SoftwareSerial mySerial(7, 8);

void setup()
{
mySerial.begin(19200);               // the GPRS baud rate   
Serial.begin(19200);               // the GPRS baud rate   
delay(2000);
mySerial.println("ATDxxxxxxxxx;"); // xxxxxxxxx is the number you want to dial.  

if(mySerial.available())

Serial.print((unsigned char)mySerial.read());


delay(10000); 
delay(10000); 

mySerial.println("ATH"); //End the call.
if(mySerial.available())

Serial.print((unsigned char)mySerial.read());
}


void loop()
{
//Do nothing
}

Using AT Commands to Control GPIO and PWM pins
Note: GPIOs,PWMs and ADC of the SIM900 module are all 2V8 logic.

#include <SoftwareSerial.h>

SoftwareSerial mySerial(7, 8);

void setup()
{
mySerial.begin(19200);               // the GPRS baud rate   
Serial.begin(19200);               // the GPRS baud rate   
delay(2000);
}

void loop()
{
mySerial.println("AT+SPWM=1,63,100");// set PWM 1 PIN
mySerial.println("AT+SPWM=2,63,50");// set PWM 2 PIN

mySerial.println("AT+SGPIO=0,1,1,1");// set GPIO 1 PIN to 1
mySerial.println("AT+SGPIO=0,12,1,1");
delay(1000);  

mySerial.println("AT+SGPIO=0,1,1,0");// set GPIO 1 PIN to 0
mySerial.println("AT+SGPIO=0,12,1,0");
delay(1000);    
}

A Simple Source Code Example
The demo code below is for the Xduino to send SMS message/dial a voice call/submit a http request to a website and upload datas to the pachube. It has been tested on Arduino Duemilanove but will work on any compatible variant, plesse note that this sketch uses the sorfware UART of ATmega328P. please follow the following steps for running this sketch.
With the GPRS Shield removed, download this sketch into your Arduino.
Disconnect the Xduino from USB port to remove power source.
Set the Serial Port jumpers on the GPRS Shield in SWserial position, to use the Soft Serial port of Arduino.
Connect the antenna to the GPRS Shield and insert the SIM Card.
Mount the GPRS Shield on Arduino.
Connect the Arduino to the computer by USB, and fire up your favorite serial terminal software on computer, choose the COM port for Arduino, set it to operate at 19200 8-N-1.
Type command in the terminal to execute different function, threr are 4 functions in the demo:
If you input 't', the demo will send a SMS message to another cellphone which you set(you need set the number in the code);
If you input 'd', the program will dial a call to the other cellphone that you set(it is also need you set in the code );
If you input 'h', it will submit a http request to a web that you want to access(it need you set the web adress in the code), it will return a string from the website if it goes correctly;
If you input 's', it will upload the datas to the pachube(for detail you can refer to the explanation in the code). I strongly recommend you input 'h' before input 's', because uploading datas to the pachube need do some setting, after execute the function of submit a http request, the setting will be set.
If the program returns error in the terminal after you typed the command, don't worry, just try input the command again.

SoftwareSerial library Notes:
With Arduino 1.0 you should be able to use the SoftwareSerial library included with the distribution (instead of NewSoftSerial). However, you must be aware that the buffer reserved for incoming messages are hardcoded to 64 bytes in the library header, "SoftwareSerial.h":
#define _SS_MAX_RX_BUFF 64 // RX buffer size
This means that if the GPRS module responds with more data than that, you are likely to loose it with a buffer overflow! For instance, reading out an SMS from the module with "AT+CMGR=xx" (xx is the message index), you might not even see the message part because the preceding header information (like telephone number and time) takes up a lot of space. The fix seems to be to manually change _SS_MAX_RX_BUFF to a higher value (but reasonable so you don't use all you precious memory!)
The Softwareserial library has the following limitations (taken from arduino page) If using multiple software serial ports, only one can receive data at a time. http://arduino.cc/hu/Reference/SoftwareSerial This means that if you try to add another serial device ie grove serial LCD you may get communication errors unless you craft your code carefully.

