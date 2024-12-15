![floranet-hierarchy](https://github.com/user-attachments/assets/95fc262e-be3e-42b9-8de7-18b1926aaf2f)

_Figure 1 - FloraNet Architecture_

## Table of Contents
- [FloraNet User Manual](floranet-user-manual)
  - [FloraNet](floranet-user-manual#floranet)
    - [Petal Radio](floranet-user-manual#petal-radio)
    - [FloraNet Firmware](floranet-user-manual#floranet-firmware)
    - [FloraNet Web-Application](floranet-user-manual#floranet-web-application)
- [Setting Up the Petal Radio](setting-up-the-petal-radio)
  - [Firmware](setting-up-the-petal-radio#firmware)
    - [Creating the Build Environment](setting-up-the-petal-radio#creating-the-build-environment)
    - [Modifying the Configuration File](setting-up-the-petal-radio#modify-the-configuration-file)
    - [Uploading Firmware to Petal](setting-up-the-petal-radio#uploading-firmware-to-petal)
    - [Writing to the SD-card](setting-up-the-petal-radio#writing-to-the-sd-card)
  - [Powering The Petal](setting-up-the-petal-radio#powering-the-petal)
    - [Power Options](setting-up-the-petal-radio#power-options)
    - [Solar Power](setting-up-the-petal-radio#solar-power)
- [Using FloraNet](using-floranet)
  - [Installing Nodes](using-floranet#installing-nodes)
    - [Placement](using-floranet#placement)
    - [Enclosures](using-floranet#enclosures)
  - [Connecting To a Node](using-floranet#connecting-to-a-node)
  - [User Interface](using-floranet#user-interface)

<h1>
  <img src="https://github.com/user-attachments/assets/e184cea8-a148-42a0-8760-7777ea4b0dd9" alt="FloraNet Logo" width="5%">
  FloraNet
</h1>

FloraNet is an installed network of our custom hardware, the Petal Radio. A user can go to a Petal Radio node and press the button to activate it. Using the smartphone already in their pocket, they connect to the FloraNet Wi-Fi network and scan the QR code on the node. This brings them to our intuitive messaging web application in their browser where they can send and receive messages with other Petal nodes or emergency services using LoRa (“Long Range”) radio. FloraNet is a completely off-grid and user-friendly wide area communication solution that works with any smartphone, installed for a fraction of the cost of a cell network upgrade.

### Petal Radio
The Petal Radio is a digital radio that uses an ESP-32-S3 as a microprocessor and Semtech SX1262 based module as its radio transceiver. All schematics, board files, and other information on the Petal Radio can be found in the [hardware](https://github.com/flora-comms/flora-hardware/petal-v0_0) folder.

### FloraNet Firmware

We've written custom [firmware](https://github.com/flora-comms/flora-software/firmware) for the _Petal Radio's_, it handles tasks such as power management, the messaging protocol, and serving the web application. We are running [FreeRTOS](https://github.com/FreeRTOS) to manage these tasks and have used the [Espressif core library](https://github.com/espressif) to setup our hardware. To communicate with our radio transceiver we've made use of the [RadioLib Library](https://github.com/jgromes/RadioLib) and to serve the web-application and establish a web-socket with the client we've used the [ESPAsyncWebServer Library](https://github.com/me-no-dev/ESPAsyncWebServer).

### FloraNet Web-Application

Users can access _FloraNet_ and send messages to other nodes by using the [Web Application](https://github.com/flora-comms/flora-software/tree/main/web-app/chat-ui) we have developed. To limit file size and ensure compatibility across different browsers we have written the application using vanilla javascript, HTML and CSS. 