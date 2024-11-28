# Petal Firmware

## Build environment

Begin by Cloning (LINK TO FLORA SOFTWARE) to your computer, this repository contains the _Petal Radio's_ firmware and all the necessary files to deploy the _FloraNet_ web application. All of the files and folders referenced in this guide are located in this repository.

We've developed _FloraNet_ using the platformio extension in Visual Studio code (VSCode). If you don't have VSCode on your computer begin by [downloading and installing it](https://code.visualstudio.com/download) and [installing](https://platformio.org/install/ide?install=vscode) the platformio extension from the VSCODE extension manager.

Next open the (LINK TO FIRMWARE FOLDER) in VSCode, with platformIO installed it will recognize the platform.ini file and the build environment will be created for you.

## Config file 

Within the Flora Firmware folder there is a file called [ConfigOptions.h](LINK TO FILE), in this file there are some settings you can configure for your specific _Petal Radio_ setup.

Currently the _FloraNet_ firmware will work on the _Petal Radio_ and the LILYGO T3 S3 development board. Uncomment the board you are planning to use.

``` cpp
// ----- BOARD OPTIONS ------ //

//#define LILYGO_T3_S3_V1_2
#define PETAL_V0_0
```
There are also options to set the "LORA_MODE" of the device, changing this will adjust the bandwidth, spread factor and coding rate of the Semtech SX1262 transceiver. These adjustments ultimately provide a trade-off between transmission time and the range a packet can be sent between nodes. This can be adjusted for your specific installation, with shorter distances between nodes faster modes can be utilized, but if you are struggling to transmit messages over longer distance this can be adjusted to slower modes to increase range. 

Adjusting the "LORA_MODE" will also have an effect on the power consumption of the board, slower settings have the consequence of higher power draw from the transceiver.  

NOTE: All nodes in a network must be configured with the same LORA_MODE.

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

## Uploading firmware to Petal

Plug the _Petal Radio_ into your computer using the micro-usb port on the device. To ensure the _Petal Radio_ is in boot mode hold the boot button, then press the reset button, and then release the boot button. In platformIO you should now see a new USB device appear in the ports at the bottom of the screen.

<img src="https://github.com/user-attachments/assets/89aed82f-2219-413a-801f-b91a72cd88cd" alt="usb" width="25%">


Click the upload button in platformIO and the firmware will compile and write to the device. 

<img src="https://github.com/user-attachments/assets/93b5edc1-b456-4999-b150-6d57d98de329" alt="upload" width="25%">

Once completed press reset, the onboard LED should blink three times on a reset indicating the firmware has been successfully flashed to the _Petal Radio_.

![Screenshot 2024-11-19 at 1 04 40 PM](https://github.com/user-attachments/assets/e156a16a-4676-40cc-a7a2-c8be54e6bb1b)

## SD-Card 
 
Open the (LINK TO chat-ui) folder in VSCode, inside you will find a file titled (LINK to LOOKUP.JSON), This is where you will define the nodes in your  _FloraNet_ network. The 0th index of this JSON object is reserved to define the title of the node that you are uploading to, the remaining key-value pairs are used to give names to the nodes in your network. 

An example is shown below with a five node network that identifies this specific node as the "Tower" node. each node you plan to have in your _Floranet_ will need a line in this file. 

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

Write the contents of (LINK TO chat-ui) to a micro-sd card and insert into the card reader on the device. This _Petal Radio is now ready to be deployed into a _Floranet_!!

# Powering the Petal

## Power options 
The _Petal Radio_ can be powered via the on-board micro-usb connector or the screw terminals on bottom left corner of the board.

![power-options](https://github.com/user-attachments/assets/f23903cf-e690-4172-b07d-6a931f29c835)

The _Petal_ has an incorporated Low Voltage Disconnect (LVD) to protect connected battery cells. This will disconnect the device when the batteries reach a low voltage and reconnect it when the batteries have charged sufficiently. The LVD is designed to work with 6V and 12V LiFePO4/Lithium and 12V lead-acid/AGM battery types. The LVD is configured by placing a jumper across the pin on the bottom row which correlates to your chosen battery and the pin above it on the top row. Pin configuration is shown in the image below.

![petal-jumpers](https://github.com/user-attachments/assets/054bd60f-67df-4473-92a5-c45101b2d213)

Though _Petals_ LVD works with the three provided battery options, leaving the jumper off of the board will disconnect the LVD circuit and the board can be powered by any voltage from 3.8V to 30V.

## Solar power

The _Petal Radio_ has been designed to be used in off-grid installations powered by battery banks and solar panels. Below are some resources and guidelines for appropriately sizing the battery bank capacity and choosing a solar panel for your petal installation. We recommend choosing one of the three battery configurations designed to work with the LVD and a solar panel that has an open circuit voltage greater than the battery bank voltage, along with a charge controller suitable for your chosen batteries chemical composition. 

Begin by visiting the web-page https://pvwatts.nrel.gov , we will use this as a resource to find the average daily sun-hours(KWh/m^2/day) for a given location. Enter in your location and click through to the results page using the default system settings. I've provided an example below for the Camosun College interurban campus in Victoria, BC, Canada. 

![Screenshot 2024-11-27 at 7 01 22 PM](https://github.com/user-attachments/assets/bf0f8d19-bec8-4e99-bcb6-9245c8e20814)

It is best practice to design your solar installation for worst case scenario so it will remain powered throughout the times of the year with the least amount of sun-light. Make note of the value for the month with the lowest average sun-hours, for our example it is January with a value of 1.51.

Next open the (LINK TO SOLAR SPREADSHEET), this spreadsheet will provide some basic calculations to get you started on sizing the capacity of your battery bank and choosing a solar panel to charge the batteries. Each solar installation is different and each component in the system will have different inefficiencies and losses associated with it. As it is not feasible to provide analysis for every solar panel, battery bank, and charge controller on the market take these calculations as a bare minimum and scale the values up given your chosen equipment. 

The spreadsheet has three inputs:

* Duty Cycle - This is the percentage of time the _Petal_ will actively be in use. _ie. connected and sending messages to other nodes_
* Sun Hours - This is the value we found from https://pvwatts.nrel.gov
* No Charge life - This is the amount of days you would like the _Petal_ to remain powered given a situation where the solar panel is not producing any charge

With these values filled in you will be provided a minimum battery capacity and a minimum solar panel wattage. As noted these are approximations and there are no losses accounted for in the calculations so we recommend you BLANK.




