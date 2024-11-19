## Petal Firmware

### Build environment

Begin by Cloning (LINK TO FLORA SOFTWARE) to your computer, this repository contains the _Petal Radio's_ firmware and all the necessary files to deploy the _FloraNet_ web application. All of the files and folders referenced in this guide are located in this repository.

We've developed _FloraNet_ using the platformio extension in Visual Studio code (VSCode). If you don't have VSCode on your computer begin by [downloading and installing it](https://code.visualstudio.com/download) and [installing](https://platformio.org/install/ide?install=vscode) the platformio extension from the VSCODE extension manager.

Next open the (LINK TO FIRMWARE FOLDER) in VSCode, with platformIO installed it will recognize the platform.ini file and the build environment will be created for you.

### Config file 

Is there any configuration? our hardware only works at 915

### Uploading firmware to Petal

Plug the _Petal Radio_ into your computer using the micro-usb port on the device. To ensure the _Petal Radio_ is in boot mode hold the boot button, then press the reset button, and then release the boot button. In platformIO you should now see a new USB device appear in the ports at the bottom of the screen.

![Screenshot 2024-11-19 at 12 55 50 PM](https://github.com/user-attachments/assets/89aed82f-2219-413a-801f-b91a72cd88cd)

Click the upload button in platformIO and the firmware will compile and write to the device. 

![Screenshot 2024-11-19 at 12 59 13 PM](https://github.com/user-attachments/assets/93b5edc1-b456-4999-b150-6d57d98de329)

Once completed press reset, the onboard LED should blink three times on a reset indicating the firmware has been successfully flashed to the _Petal Radio_.

![Screenshot 2024-11-19 at 1 04 40 PM](https://github.com/user-attachments/assets/e156a16a-4676-40cc-a7a2-c8be54e6bb1b)



### SD-Card 
 
Open the (LINK TO chat-ui) folder in VSCode, inside you will find a file titled (LINK to LOOKUP.JSON), This is where you will define the nodes in your  _FloraNet_ network. The 0th index of this JSON object is reserved to define the title of the node that you are uploading to, the remaining lines are used to give names to the nodes in your network. 

An example is shown below with a five node network that identifies this specific node as the "Tower" node. each node you plan to have in your _Floranet_ will need a line in this file. 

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



