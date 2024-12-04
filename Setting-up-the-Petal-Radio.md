# Petal Firmware
Get started by cloning the [Flora Communications]() repository to your computer. 
- _This repository contains the Petal Radio's firmware and all the necessary files to deploy the FloraNet web application. All of the files and folders referenced in this guide are located in this repository._


## Creating the Build Environment

We've developed _FloraNet_ using the PlatformIO extension in Visual Studio code (VSCode). Follow these steps to get setup to program the  _Petal Radio_.

1. [Download and install](https://code.visualstudio.com/download) VSCode on your computer.
2. [Install](https://platformio.org/install/ide?install=vscode) PlatformIO from the VSCode. Extension Manager
3. Open the [Firmware]() Folder in VSCode.
   - _This Folder contains a  platform.ini file, PlatformIO will recognize this and setup the rest of the build environment for you._

<br>

## Modifying the Configuration File 
All configurable settings have been broken out into a file called [ConfigOptions.h](), this file is located within the [Firmware]() folder. Leave this file alone if you would like to flash your board with the default _FloraNet_ configuration. 

1. Uncomment the line containing the hardware you are uploading to.  
   - _Currently the _FloraNet_ firmware will work on the _Petal Radio_ and the LILYGO T3 S3 development board._ 

``` cpp
// ----- BOARD OPTIONS ------ //

//#define LILYGO_T3_S3_V1_2
#define PETAL_V0_0
```

2. Uncomment the line to set the "LORA_MODE" of the transceiver. 
     - _Changing the operating mode of the transceiver will change the data-rate (Kilobits per second) at which packets are transmitted and received by the digital radio. These adjustments ultimately provide a trade-off between transmission time and the range a packet can be sent between nodes._ 
3. Optimize settings for your installation.
     - _The transceiver mode may need to be adjusted for your specific installation, this may be a trial and error process but as a rule-of-thumb aim for the fastest mode at which you can still reliably send and receive messages._
 

:warning: **NOTE**: All nodes in a network must be configured with the same LORA_MODE.

``` cpp
#define LORA_MODE_SHORT_TURBO // 21.88 kbps

// #define LORA_MODE_SHORT_FAST     // 10.94 kbps

// #define LORA_MODE_MED_FAST       // 3.52 kbps

// #define LORA_MODE_MED_SLOW       // 1.95 kbps

// #define LORA_MODE_LONG_FAST      // 1.07 kbps

// #define LORA_MODE_LONG_MOD       // 0.34 kbps

// #define LORA_MODE_LONG_SLOW      // 0.18 kbps

// #define LORA_MODE_V_LONG_SLOW    // 0.09 kbps
```

<br>

## Uploading Firmware to Petal
Follow these steps to flash your device with the _FloraNet_ Firmware.

1. Plug the _Petal Radio_ into your computer using the micro-usb port on the device.
2. Put _Petal Radio_ into boot mode.
     - _Hold the boot button, then press the reset button, and then release the boot button. In PlatformIO you should now see a new USB device appear in the ports at the bottom of the screen._

        <img src="https://github.com/user-attachments/assets/89aed82f-2219-413a-801f-b91a72cd88cd" alt="usb" width="30%">

        _Figure 2 - USB port in PlatformIO._


3. Upload firmware to the _Petal Radio_.
   - _Click the upload button in platformIO and the firmware will compile and write to the device._

        <img src="https://github.com/user-attachments/assets/93b5edc1-b456-4999-b150-6d57d98de329" alt="upload" width="35%">

        _Figure 3 - PlatformIO upload button._
4. Confirm _Petal_ was programmed successfully. 
   - _After the program is finished compiling and writing to the board you should see the same SUCCESS indicator shown in Figure 4 in the output of VSCode. To confirm the firmware has been written successfully press RESET on the board and the LED should blink green three times_

<img src="https://github.com/user-attachments/assets/e156a16a-4676-40cc-a7a2-c8be54e6bb1b" width ="100%">

_Figure 4 - Succesful compilation and firmware upload_

<br>

## Writing to the SD-Card 

The _Petal's_ SD-Card holds the web-application files, and other files necessary for the functionality of _FloraNet_. Follow these steps to configure your network and write these files to your _Petal's_ SD-Card.

1. Open the file [LOOKUP.JSON]() in a text editor. 
   - _This file contains the information to address the nodes in the FloraNet network._
2. Name the nodes in your network.
   - _Each_ `"KEY":"VALUE"` _pair in this file represents a node in the network._
   - _Starting at key_ `"1"` _add a new line to this file for each node in your network, associating each numbered address with a descriptive title for the node._ 
3. Address the node you're writing to.
   - _The_ `"VALUE"` _at_ `"KEY" "0"` _is reserved for the address of the node that has access to this file. Without quotations write the number you've associated with this node in that location._

   - _An example is shown below with a five node network that identifies this specific node as the "Tower" node._

```cpp
{
    "0":5,
    "1":"Tent",
    "2":"Noyse",
    "3":"Blueberry",
    "4":"T-Hut",
    "5":"Tower",
    "6":"Meadow"
}
```
4. Write the contents of the [chat-ui]() folder to a micro-sd card and then insert the SD-card into the card reader on the _Petal Radio_.

<br>

# Powering the Petal
:warning: **NOTE**: An antenna must be plugged into the Semtech module before applying power to the device.

## Power options 
The _Petal Radio_ can be powered via the on-board micro-usb connector or the screw terminal connector on the bottom left corner of the board. It also contains a built in Low Voltage Disconnect (LVD) circuit to protect connected battery cells. If powering the _Petal_ via the USB connector the LVD will not be in use.

![power-options](https://github.com/user-attachments/assets/f23903cf-e690-4172-b07d-6a931f29c835)
_Figure 5 - Petal Radio power options_

Follow these steps to configure the _Petal's_ power supply.

1. Choose your battery's chemical composition and voltage.
   -  _The LVD is designed to work with 6V and 12V LiFePO4 and 12V lead-acid/AGM battery types._
2. Place battery selection jumpers.
   - _The LVD is configured by placing a jumper across the pin on the bottom row which correlates to your chosen battery and the pin above it on the top row. Pin configuration is shown in the Figure 6._

![batt-select](https://github.com/user-attachments/assets/db12af88-d08e-40d2-bdab-b643082ffcd9)
_Figure 6 - Battery selction headers_


:warning: **NOTE**: To disconnect the LVD circuit from the board, leave the jumper off of the battery configuration headers. This will allow for full range of the _Petal's_ power supply, which can operate with an input voltage of 3.8V to 30V. 

<br>

## Solar power

The _Petal Radio_ has been designed to be used in off-grid installations powered by battery banks and solar panels. Use the resources and guidelines below to assist in choosing your batteries and solar panel.

1. Begin by visiting the web-page https://pvwatts.nrel.gov.
   -  _Use this as a resource to find the average daily sun-hours(KWh/m^2/day) for a given location._
2. Enter in your location and visit results page using default settings.
3. Obtain solar radiation data.
   - _It is best practice to design your solar installation for the worst case scenario, make note of the sun-hours for the month with the lowest averge value of sun-hours per day._
   - _Figure 7 shows solar radiation data at Camosun College, Interurban Campus  in Victoria, BC, Canada. January has the lowest average sun-hours per day with a value of 1.51 sun-hours, we will use this number in further steps._

   ![Screenshot 2024-11-27 at 7 01 22 PM](https://github.com/user-attachments/assets/bf0f8d19-bec8-4e99-bcb6-9245c8e20814)
   _Figure 7 - Camosun College solar radiation data._
4. Open the [Petal Solar Calculator]() and fill in parameters.
   -  _The spreadsheet has the following parameters._
      - _Duty Cycle - This is the percentage of time the Petal will actively be in use. (ie. connected and sending messages to other nodes_) 
      - _Sun Hours - This is the value found from https://pvwatts.nrel.gov_.
      - _No Charge Life - This is the amount of days you would like the Petal to remain powered given a situation where the solar panel is not producing any charge_.
      - _Battery Bank Voltage - The voltage of your chosen battery bank configuration_.
5. Utilize Recommeded Values.
   - _The spreadsheet will provide you with three recomendations_.
      - _Minimum Solar Panel Voltage_.
      - _Minimum battery bank capacity_.
      - _Minimum solar panel wattage_.

:warning: **NOTE**: The provided calculations are to be used as a starting point for designing a solar panel power supply for the _Petal_. A given location or piece of equipment in your setup may have additional design considerations.  

