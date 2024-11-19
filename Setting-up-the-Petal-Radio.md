## Petal Firmware

### Build environment

We've developed _Floranet_ using the platformio extension in Visual Studio code (vsCode). If you don't have vsCode downloaded on your computer begin by downloading it and installing the platformio extension(LINKS & SCREENSHOTS). Next clone (LINK TO FIRMWARE FOLDER) and open in vsCode, with platformIO downloaded it will recognize the platform.ini file and the build environment will be created for you.

### Config file 

Is there any configuration? our hardware only works at 915

### Uploading firmware to Petal

Plug the _Petal Radio_ into your computer using the micro-usb port on the device. To ensure the _Petal Radio_ is in boot mode hold the boot button, then press the reset button, and then release the boot button. In platformIO you should now see a new USB device appear in the ports at the bottom of the screen (SCREENSHOT). Click the build button in platformIO (SCREENSHOT)and the firmware will compile and write to the device. Once completed (SCREENSHOT) press reset, the onboard LED should blink three times on a reset indicating the firmware has been successfully flashed to the _Petal Radio_.

### SD-Card 
 
Open the (LINK TO chat-ui) folder in vsCode, inside you will find a file titled (LINK to LOOKUP.JSON), This is where you will define the nodes in your network. The 0th index of this JSON object is reserved to define the title of the node that you are uploading to, the remaining lines are used to give names to the nodes in your network. An example is shown below with a five node network that identifies this specific node as the "Tower" node. each node you plan to have in your _Floranet_ will need a line in this file. 

`
{
    "0":5,
    "1":"Tent",
    "2":"Noyse",
    "3":"Blueberry",
    "4":"T-Hut",
    "5":"Tower",
    "6":"Meadow"
}
`

Write the contents of (LINK TO chat-ui) to a micro-sd card and insert into the card reader on the device. This _Petal Radio is now ready to be deployed into a _Floranet_!!

## Powering the Petal

### Power options 
USB, 2 lithium cells, etc.
### Solar power
Sizing batteries and panel for an installation at Camosun college 



