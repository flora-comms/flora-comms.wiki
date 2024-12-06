# Petal Firmware

Get started by cloning the [Flora Communications Software](https://github.com/flora-comms/flora-software) repository to your computer. 

This repository contains the Petal Radio's firmware and all the necessary files to deploy the FloraNet web application. All of the files and folders referenced in this guide are located in this repository.

## Creating the Build Environment

We've developed FloraNet using the PlatformIO extension in Visual Studio code (VSCode). Follow these steps to setup the build environment.

1. [Download and install](https://code.visualstudio.com/download) VSCode on your computer.
2. [Install](https://platformio.org/install/ide?install=vscode) PlatformIO from the VSCode Extension Manager
3. Open the [Firmware]() Folder in VSCode.
   - _This folder contains a  platform.ini file, PlatformIO will recognize this and setup the rest of the build environment for you._

## Modifying the Configuration File 
All configurable settings exist in a file called [ConfigOptions.h](https://github.com/flora-comms/flora-software/tree/main/firmware/include/ConfigOptions.h), located in the Firmware folder. Leave this file alone if you would like to flash your board with the default FloraNet configuration. 

1. Go to the board options section and uncomment the line containing the hardware you are uploading to.  
   - _Currently the FloraNet firmware will work on the Petal Radio and the LILYGO T3 S3 development board._ 

``` cpp
// ConfigOptions.h //
// ...
// ----- BOARD OPTIONS ------ //

//#define LILYGO_T3_S3_V1_2
#define PETAL_V0_0
```

2. Go to the `LORA MODE` section and uncomment the appropriate `LORA_MODE` for the transceiver.
     - _Changing the operating mode of the transceiver changes the data rate (kbps = kilobits per second) of the LoRa radio, trading throughput for range._
     - _Higher data rates will have a shorter range. We named each mode with a reference to their relative range capabilities. For a more complete discussion on this and to see where our values came from, see the [Meshtastic Documentation](https://meshtastic.org/docs/overview/radio-settings/#presets)._
3. Optimize settings for your installation.
     - _The LORA_MODE depends on the installation. Networks in dense forests, and hilly terrain will require longer-range modes or Petals spaced more closely together. Networks that have a lot of regular users will need higher throughput modes to handle the message load._
     - _This may be a trial and error process, so aim for the fastest mode at which you can still reliably send and receive messages._
 

:warning: **NOTE**: All nodes in a network must be configured with the same LORA_MODE.

``` cpp
// ConfigOptions.h
// ...
// ------ LORA MODE -------- //

#define LORA_MODE_SHORT_TURBO // 21.88 kbps

// #define LORA_MODE_SHORT_FAST     // 10.94 kbps

// #define LORA_MODE_MED_FAST       // 3.52 kbps

// #define LORA_MODE_MED_SLOW       // 1.95 kbps

// #define LORA_MODE_LONG_FAST      // 1.07 kbps

// #define LORA_MODE_LONG_MOD       // 0.34 kbps

// #define LORA_MODE_LONG_SLOW      // 0.18 kbps

// #define LORA_MODE_V_LONG_SLOW    // 0.09 kbps
```

## Uploading Firmware to the Petal
Follow these steps to flash your device with the FloraNet Firmware.

1. Plug the Petal Radio into your computer using the micro-USB port on the device.
2. Put the Petal into boot mode by pressing and releasing the reset button while holding down the boot button.
   - _Along the bottom ribbon in VS Code, PlatformIO should show a new USB device appear in the ports at the bottom of the screen._

   <figure>
      <img src="https://github.com/user-attachments/assets/89aed82f-2219-413a-801f-b91a72cd88cd" alt="usb" width="30%">
      <br>
      <figcaption><b>Figure 2 - USB port in PlatformIO.</b></figcaption>
   </figure>
   
   - _If the device doesn't appear, double check that the USB cable you are using is not power-only. This is a common issue with most cheap USB cables._


3. Click the upload button in platformIO and wait for the firmware to compile and write to the device.
   <figure>
      <img src="https://github.com/user-attachments/assets/93b5edc1-b456-4999-b150-6d57d98de329" alt="upload" width="35%">
      <figcaption><b>Figure 3 - The upload button in PlatformIO in the bottom left of the screen.</b></figcaption>
   </figure>
      

4. Confirm Petal was programmed successfully. 
   - _After the program is finished compiling and writing to the board you should see the same SUCCESS indicator shown in Figure 4 in the output of VSCode. To confirm the firmware has been written successfully, press RESET on the board. The LED should blink green three times._
   <figure>
      <img src="https://github.com/user-attachments/assets/e156a16a-4676-40cc-a7a2-c8be54e6bb1b" width ="100%">
      <figcaption><b>Figure 4 - Successful compilation and upload message.</b></figcaption>
   </figure>

## Configuring the SD Card

The Petal's SD card holds FloraNet files too large to store in the MPU's internal memory like the web app, network configuration look-up tables, and chat history logs. Follow this guide to configure and format the SD card correctly.

Each Petal in the network requires a unique node ID and name to identify which message came from which node. When a network is set up, the SD card in each Petal needs a list of the node IDs and the associated names of all the nodes in the network, as well as its own node ID. Before the SD card can be installed in the Petal, this lookup table needs to be configured.

:warning: **Note** These steps will need to be done for each Petal Radio.

1. Open the [web-app/chat-ui](https://github.com/flora-comms/flora-software/tree/main/web-app/chat-ui) folder in a text editor.

2. In the `data` folder, open `lookup.JSON` to edit it. 
   - _This file contains the information to address the nodes in the FloraNet network._
   - _Each_ `"KEY":"VALUE"` _pair in this file represents a node in the network. The `"KEY"` is the node ID, and the `"VALUE"` is the name of the node associated with that ID._

3. Starting with key `"1"`, add a `"KEY":"VALUE"` pair for each node in your network, associating each key with a descriptive name for the node.
   - _`"KEY":"VALUE"` pairs must be separated by commas and not be outside the enclosing `{}` parentheses._

4. Determine which node this SD card will be in. Enter the key `"0"` and that Petal's node ID as an integer (i.e. without `""`) as its associated value.
   - _The `"0"` key in each Petal's copy of `lookup.JSON` is reserved for that Petal's node ID. The rest of the lookup table does not change._
   - _An example of `lookup.JSON` is shown below with a five node network that identifies this specific node as the "Tower" node._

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
5. Copy the contents of the [chat-ui](https://github.com/flora-comms/flora-software/tree/main/web-app/chat-ui) folder to a micro-SD card and insert the card into the slot on the Petal Radio.

6. Repeat steps 2 - 5 for each Petal's SD card in the network.
   - _Once the lookup table is written, only the `"0"` key value will need to be modified. The rest of the lookup table should not change._

# Powering the Petal

The Petal Radio can be powered via the on-board micro-usb connector or the screw terminal connector on the bottom left corner of the board. It also contains a built in Low Voltage Disconnect (LVD) circuit to protect connected battery cells. The LVD can be configured for 6V and 12V LFP (LiFePO4) or 12V lead-acid/AGM battery types.

:warning: **NOTE**: An antenna must be plugged into the Semtech module before applying power to the device.

## Power options 

<figure>
   <img src="https://github.com/user-attachments/assets/f23903cf-e690-4172-b07d-6a931f29c835" width ="50%">
   <figcaption><b>Figure 5 - Petal Radio power options.</b></figcaption>
</figure>

Follow these steps to configure the Petal's power supply for LVD-supported battery types.

1. Determine if your battery is lithium iron phospate, lead-acid/AGM, or another type.
   -  _The LVD is designed to work with 6V and 12V LiFePO4 and 12V lead-acid/AGM battery types._
2. Find the P1 pin headers on the Petal Radio.
3. Referring to **Figure 6**, place a jumper across the pin for your battery type and the pin above it.
<figure>
<img src=https://github.com/user-attachments/assets/db12af88-d08e-40d2-bdab-b643082ffcd9 width = 50% alt="Figure 6 - Battery selction headers">
<figcaption><b>Figure 6 - Battery selction headers.</b></figcaption>
</figure>

   - _Incorrectly placing the pin header will not damage the board, but the LVD will not function correctly. The Petal may also enter a false disconnect state, preventing it from powering up at all. This can be solved by removing the pin header. The LVD can be tested and verified by connecting a variable voltage supply to the battery terminals and sweeping the range of voltages for you desired battery type found in **Table 1** below and verifying that the board is powered above the disconnect voltage and unpowered below the reconnect voltage._

<figure>
<figcaption><b>Table 1 - The LVD voltage settings for each battery type.</b></figcaption> <br>
<img src=https://github.com/user-attachments/assets/b6c897d0-42af-497f-9593-25db0a444800 width = 50% alt="The LVD voltage settings for each battery type">
</figure>

:warning: **NOTE**: When powering over the USB or with a battery type not supported by the LVD, leave the jumper off of the battery configuration header. The Petal will accept an input voltage range of 3.8V to 30V, but it will no longer have the LVD functionality.

## Solar power

The Petal Radio has been designed to be used in off-grid installations powered by battery banks and solar panels. Use the resources and guidelines below to assist in choosing your batteries and solar panel.

1. Visit the web-page https://pvwatts.nrel.gov.
   -  _Use this as a resource to find the average daily sun-hours(KWh/m^2/day) for a given location._
2. Enter in your location and visit results page using default settings.
3. Obtain solar radiation data.
   - _It is best practice to design your solar installation for the worst case scenario, make note of the sun-hours for the month with the lowest averge value of sun-hours per day._
   - _**Figure 7** shows solar radiation data at Camosun College, Interurban Campus  in Victoria, BC, Canada. January has the lowest average sun-hours per day with a value of 1.51 sun-hours, we will use this number in further steps._

<figure>
<img src=https://github.com/user-attachments/assets/bf0f8d19-bec8-4e99-bcb6-9245c8e20814>
<figcaption><b>Figure 7 - Camosun College solar radiation data.</b></figcaption>
</figure>

4. Open the [Petal Solar Calculator]() and fill in parameters.
   -  _The spreadsheet has the following parameters:_
      - _**Duty Cycle** - This is the percentage of time the Petal will actively be in use. (ie. connected and sending messages to other nodes_) 
      - _**Sun Hours** - This is the value found from https://pvwatts.nrel.gov_.
      - _**No Charge Life** - This is the amount of days you would like the Petal to remain powered given a situation where the solar panel is not producing any charge_.
      - _**Battery Bank Voltage** - The voltage of your chosen battery bank configuration_.
5. Use the recommended values to size your battery appropriately.
   - _The spreadsheet will provide you with three recomendations_.
      - _**Minimum Solar Panel Voltage** - The minimum open-circuit voltage of your solar panel._
      - _**Minimum solar panel wattage** - The minimum solar panel wattage output **AFTER** the charge controller._
      - _**Minimum battery bank capacity** - The minimum mAh your battery bank should be_.

:warning: **NOTE**: The provided calculations are to be used as a starting point for designing a solar panel power supply for the Petal. A given location or piece of equipment in your setup may have additional design considerations.  

