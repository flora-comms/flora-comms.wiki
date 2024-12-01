# Petal Firmware
Get started by cloning [Flora Communications]() Repository to your computer. 
- _this folder contains the _Petal Radio's_ firmware and all the necessary files to deploy the _FloraNet_ web application. All of the files and folders referenced in this  guide are located in this repository._

<br>

## Creating the build environment

We've developed _FloraNet_ using the PlatformIO extension in Visual Studio code (VSCode). Follow these steps to get setup to program the  _Petal Radio_.

1. [Download and install](https://code.visualstudio.com/download) VSCode on your computer
2. [Install](https://platformio.org/install/ide?install=vscode) PlatformIO from the VSCode Extension Manager
3. Open the [Firmware]() Folder in VSCode
   - _This Folder contains a  platform.ini file, PlatformIO will recognize this and setup the rest of the build environment for you_

<br>

## Modify the Configuration file 
All configurable settings have been broken out into a file called [ConfigOptions.h](), this file can be located within the [Firmware]() folder. Leave this file alone if you would like to flash your board witht he default _FloraNet_ configuration. 

1. Uncomment the line containing the hardware you are uploading to  
   - _Currently the _FloraNet_ firmware will work on the _Petal Radio_ and the LILYGO T3 S3 development board._ 

``` cpp
// ----- BOARD OPTIONS ------ //

//#define LILYGO_T3_S3_V1_2
#define PETAL_V0_0
```

1. Uncomment the line to set the "LORA_MODE" of the transceiver 
     - _Changing the operating mode of the transceiver will change the data-rate (Kilobits per second) at which packets are transmitted and received by the digtial radio. These adjustments ultimately provide a trade-off between transmission time and the range a packet can be sent between nodes._ 
2. Optimize settings for your installation
     - _The transceiver mode may need to be adjusted for your specific installation, this may be a trial and error process but as a rule-of-thumb aim for the fastest mode at which you can still reliably send and receive messages_.
 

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

## Uploading firmware to Petal
Follow these steps to flash your device with the _FloraNet_ Firmware.

1. Plug the _Petal Radio_ into your computer using the micro-usb port on the device.
2. Put _Petal Radio_ into boot mode 
     - _Hold the boot button, then press the reset button, and then release the boot button. In PlatformIO you should now see a new USB device appear in the ports at the bottom of the screen._

        <img src="https://github.com/user-attachments/assets/89aed82f-2219-413a-801f-b91a72cd88cd" alt="usb" width="30%">


3. Upload firmware to the _Petal Radio_
   - _Click the upload button in platformIO and the firmware will compile and write to the device._

        <img src="https://github.com/user-attachments/assets/93b5edc1-b456-4999-b150-6d57d98de329" alt="upload" width="35%">
4. Confirm _Petal_ was programmed successfully 
   - _After the program is finshed compiling and writing to the board you should see the same SUCCESS indicator in the output of VSCode. To confirm the firmware has been written successfully press RESET on the board and the LED should blink green three times_

<img src="https://github.com/user-attachments/assets/e156a16a-4676-40cc-a7a2-c8be54e6bb1b" width ="100%">

## Wrting to the SD-Card 

The _Petal's_ SD-Card holds the web-application files, and other files necessary for the functionality of _FloraNet_. Follow these steps to configure your network and write these files to your _Petal's_ SD-Card.

1. Open the file [LOOKUP.JSON]() in a text editor 
   - _This file contains the information to address the nodes in the FloraNet network_.
2. Name the nodes in your network
   - _Each_ `"KEY":"VALUE"` _pair in this file represents a node in the network._
   - Starting at key `"1"` add a new line to this file for each node in your network, associating each numbered address with an descriptive title for the node. 
3. Address the node you're writing to
   - _The_ `"VALUE"` _at_ `"KEY" "0"` _is reserved for the address of the node that that has access to this file. Without quotations write the number you've associated with this node in that location._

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
4. Write the contents of the [chat-ui]() folder to a micro-sd card and then insert the SD-card into the card reader on the device


# Powering the Petal
:warning: **NOTE**: An antenna must be plugged into the Semtech module before applying power to the device

## Power options 
The _Petal Radio_ can be powered via the on-board micro-usb connector or the screw terminal connector on bottom left corner of the board. It also contains a built in Low Voltage Disconnect (LVD) circuit to protect connected battery cells. If powering the _Peta_ via the USB connector the LVD will not be in use.

![power-options](https://github.com/user-attachments/assets/f23903cf-e690-4172-b07d-6a931f29c835)
Follow these steps to configure the _Petal's_ power supply.

1. Choose your battery's chemical composition and voltage
   -  _The LVD is designed to work with 6V and 12V LiFePO4 and 12V lead-acid/AGM battery types._
2. Place battery selection jumpers
   - _The LVD is configured by placing a jumper across the pin on the bottom row which correlates to your chosen battery and the pin above it on the top row. Pin configuration is shown in the image below._
![petal-jumpers](https://github.com/user-attachments/assets/054bd60f-67df-4473-92a5-c45101b2d213)


:warning: **NOTE**: To disconnect the LVD circuit from the board, leave the jumper off of the battery configuration headers. This will allow for full range of the _Petal's_ power supply, which can operate with an input voltage of 3.8V to 30V. 


## Solar power

The _Petal Radio_ has been designed to be used in off-grid installations powered by battery banks and solar panels. Use the resources and guidelines below to assist in choosing your batteries and solar panel.

1. Begin by visiting the web-page https://pvwatts.nrel.gov
   -  _we will use this as a resource to find the average daily sun-hours(KWh/m^2/day) for a given location._
2. Enter in your location and visit results page using default settings
3. Obtain solar radiation data
   - _It is best practice to design your solar installation for worst case scenario, make note of the sun-hours for the month with the lowest value_
   - _Below is a screenshot of the solar data at Camosun College, Interurban Campus  In Victoria, BC, Canada. January has the lowest average sun-hours per day with a value of 1.51, we will use this number in further steps_

   ![Screenshot 2024-11-27 at 7 01 22 PM](https://github.com/user-attachments/assets/bf0f8d19-bec8-4e99-bcb6-9245c8e20814)
4. Open the [Petal Solar Calculator]() and fill in parameters
   -  _The spreadsheet has the following parameters_
      - _Duty Cycle - This is the percentage of time the Petal will actively be in use. ie. connected and sending messages to other nodes_ 
      - _Sun Hours - This is the value we found from https://pvwatts.nrel.gov_
      - _No Charge life - This is the amount of days you would like the Petal to remain powered given a situation where the solar panel is not producing any charge_
      - _Battery Bank Voltage - The voltage of your chosen battery bank configuration_
5. 
 


for appropriately sizing the battery bank capacity and choosing a solar panel for your petal installation. We recommend choosing one of the three battery configurations designed to work with the LVD and a solar panel that has an open circuit voltage greater than the battery bank voltage, along with a charge controller suitable for your chosen batteries chemical composition. 

Begin by visiting the web-page https://pvwatts.nrel.gov , we will use this as a resource to find the average daily sun-hours(KWh/m^2/day) for a given location. Enter in your location and click through to the results page using the default system settings. I've provided an example below for the Camosun College interurban campus in Victoria, BC, Canada. 

![Screenshot 2024-11-27 at 7 01 22 PM](https://github.com/user-attachments/assets/bf0f8d19-bec8-4e99-bcb6-9245c8e20814)

It is best practice to design your solar installation for worst case scenario so it will remain powered throughout the times of the year with the least amount of sun-light. Make note of the value for the month with the lowest average sun-hours, for our example it is January with a value of 1.51.

Next open the (LINK TO SOLAR SPREADSHEET), this spreadsheet will provide some basic calculations to get you started on sizing the capacity of your battery bank and choosing a solar panel to charge the batteries. Each solar installation is different and each component in the system will have different inefficiencies and losses associated with it. As it is not feasible to provide analysis for every solar panel, battery bank, and charge controller on the market take these calculations as a bare minimum and scale the values up given your chosen equipment. 

The spreadsheet has three inputs:

* Duty Cycle - This is the percentage of time the _Petal_ will actively be in use. _ie. connected and sending messages to other nodes_
* Sun Hours - This is the value we found from https://pvwatts.nrel.gov
* No Charge life - This is the amount of days you would like the _Petal_ to remain powered given a situation where the solar panel is not producing any charge

With these values filled in you will be provided a minimum battery capacity and a minimum solar panel wattage. As noted these are approximations and there are no losses accounted for in the calculations so we recommend you BLANK.




