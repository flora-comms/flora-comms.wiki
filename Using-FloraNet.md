## Installing Nodes
We've tested various Semtech SX1262 based LoRa devices in the forests of the Pacific northwest and confirmed that even through the dense trees they were able to transmit and receive messages upwards of a kilometer.
### Placement
When installing petal nodes the two main considerations are range between other nodes and available sunlight. Below are some tips to consider when scouting out node locations.

1. Look for high points using topographical maps.
    - _The range of a Petal Radio will be greatly increased by installing nodes within line of sight of each other_.
2. Perform range testing.
    - _Have one person at a proposed node location, and another person walk away from the node sending messages every 50m until you are no longer reliably transceiving messages_.
    - _Use a GPS application to plot successful and unsuccessful transmissions to analyze further in the future, see Figure 8 for an example of this_.
3. Look for sunny locations.
    - _Petal nodes are designed to run off of solar power, look for open clearings to install your nodes and install them south facing in the northern hemisphere and north facing in the southern hemisphere_.

<img src = "https://github.com/user-attachments/assets/302ffe55-0217-4676-9826-00ed365fe41f" width = "40%">

_Figure 8 - Range testing plotted in GPS application._

<br>

### Enclosures
1. Installations for indoor locations.
    - _For indoor installations or when prototyping with the Petal Radio we have developed a 3d printable enclosure. The [STL file]() for this enclosure can be found in the hardware folder_
2. Installations for ourdoor locations.
    - _Petal Radios installed outdoors need to enclosed in a water proof enclosure. We advise the enclosure that houses the Petal along any connectors used for penetrations comply with the requirements for IP67 ingress protection_.

<img src="https://github.com/user-attachments/assets/79ee0d16-e90f-43b8-8b6f-9fd3f0572240" width = "55%">

Figure 9 - 3d Printed enclosure along with an example of a outdoor enclosure for the _Petal Radio_.
 
<br>

## Connecting to a Node
We've designed FloraNet so it is compatible with any smart-phone with a modern web-browser. Follow these steps to connect to a node and begin messaging.

1. Connect to the Node.
    - _Each Petal node is equipped with a button to initiate the local wifi access point, press this button and then connect to the network called FloraNet._

<img src="https://github.com/user-attachments/assets/4d633a1c-3848-4565-9c9d-e41caf0843a5" alt="floranet_wifi" width="50%">

_Figure 10 - FloraNet Access Point_. 

2. Launch the web-application.
    - _The web-application can be accessed by vising floranet.local in your phones web-browser or by scanning the QR-code in Figure 11._

<img src="https://github.com/user-attachments/assets/c806ed32-8543-42b0-a421-986e90a2ea76" alt="floranet-qr-code" width="40%">

_Figure 11 - floranet.local QR-code._

:warning: **NOTE**: The web-application will close the connection to reserve the nodes battery after five minutes of inactivity. In the event of a timeout repeat steps one and two to reconnect to the node.

<br>

## User interface

We've designed the user interface to be intuitive for any user that loads it on their phone. To accomplish this we designed it to resemble what is seen on most modern messaging applications. Below are some features of the web-application.

1. Send messages messages to other nodes in the network.
    - _The maximum message length in FloraNet is 251 characters, the input field will stop accepting characters when that number is reached._
2. Receive messages from other nodes in the network.
    - _Scroll up in the chat window to reveal previous messages, the chat history is stored on the SD-card so FloraNet will retain messages after power-cycles._
3. Send an SOS message to call for help.
    - _Pressing the SOS button will prompt users to confirm before the message is sent. SOS messages will appear red in the chat, alerting the rest of the network of an emergency at the node that sent it._

<img src="https://github.com/user-attachments/assets/3075f72c-de0c-4b66-86d7-fb4d12886d68" width = "90%">

_Figure 12 - FloraNet Web Application_.

