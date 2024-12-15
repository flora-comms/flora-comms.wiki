## Installing Nodes
We've tested various Semtech SX1262-based LoRa devices in the forests of the Pacific Northwest and confirmed that even through the dense trees they were able to transmit and receive messages upwards of a kilometer.

### Placement

When installing petal nodes the two main considerations are range between other nodes and available sunlight. Below are some tips to consider when scouting out node locations.

1. Look for high points using topographical maps.
    - _The range of a Petal Radio will be greatly increased by installing nodes within line of sight of each other_.
2. Perform range testing.
    - _Have one person at a proposed node location, and another person walk away from the node sending messages every 50m until you are no longer reliably transceiving messages_.
    - _Use a GPS application to plot successful and unsuccessful transmissions to analyze further in the future, see **Figure 8** for an example of this_.
3. Look for sunny locations.
    - _Petal nodes are designed to run off of solar power and batteries. Look for open clearings to install your nodes and install the solar panel south facing in the northern hemisphere and north facing in the southern hemisphere_.

<figure>
<img src = "https://github.com/user-attachments/assets/302ffe55-0217-4676-9826-00ed365fe41f" width = "40%">
<br>
<figcaption><b>Figure 8 - Range testing plotted in GPS application. All colour pins denote the successful transmission and acknowledgement of a message. The green pins note open areas with south facing solar irradiation.</b><figcaption>
</figure>

### Enclosure

The Petal Radio should be kept in an enclosure to protect it from the elements. We've made some recommendations below.

#### Indoor Installations

For indoor installations or when prototyping with the Petal Radio, we developed a 3D-printable enclosure. The STL files for this enclosure can be found [here](https://github.com/flora-comms/flora-hardware/tree/main/petal-v0_0/enclosure).

#### Outdoor Installations

Petal Radios installed outdoors need to be enclosed in a water proof enclosure. We advise the enclosure that houses the Petal along any connectors used for penetrations comply with IP67 or an equivalent standard.

Wire an external normally-open button outside the enclosure to the terminal next to the USER button on the Petal so that the enclosure can remain water-tight.

<figure>
<img src="https://github.com/user-attachments/assets/79ee0d16-e90f-43b8-8b6f-9fd3f0572240" width = "55%">
<br>
<figcaption><b>Figure 9 - 3D-printed enclosure along with an example of an outdoor enclosure for the Petal Radio.</b></figcaption>
</figure>

## Connecting to a Node

We've designed _FloraNet_ so it is compatible with any smart-phone with a modern web-browser. Follow these steps to connect to a node and begin messaging.

1. Press the Wi-Fi activation button.
    - _Each Petal node is equipped with a button to wake it up from sleep and start the Wi-Fi network._

2. Connect to the _FloraNet_ Wi-Fi access point using a smartphone or desktop.

<figure>
<img src="https://github.com/user-attachments/assets/4d633a1c-3848-4565-9c9d-e41caf0843a5" alt="floranet_wifi" width="40%">
<br>
<figcaption><b>Figure 10 - FloraNet Access Point.</b></figcaption>
</figure> 
<br>
<br>

3. Scan the QR code shown in **Figure 11** or navigate to _floranet.local_ in your web browser to launch the web app.

<figure>
<img src="https://github.com/user-attachments/assets/c806ed32-8543-42b0-a421-986e90a2ea76" alt="floranet-qr-code" width="30%">
<br>
<figcaption><b>Figure 11 - floranet.local QR-code.</b></figcaption>
</figure>
<br>
<br>

:warning: **NOTE**: The web-application will close the connection to reserve the nodes battery after five minutes of inactivity. In the event of a timeout, repeat the above steps to reconnect to the node.

## User interface

We've designed the user interface to be intuitive for any user that loads it on their phone. To accomplish this we designed it to resemble what is seen on most modern messaging applications. Below are some features of the web-application.

1. Send messages messages to other nodes in the network.
    - _The maximum message length in FloraNet is 251 characters. The input field will stop accepting characters when that number is reached._
2. Receive messages from other nodes in the network.
    - _Scroll up in the chat window to reveal previous messages. The chat history is stored on the SD-card so FloraNet will retain messages after power-cycles._
3. Send an SOS message to call for help.
    - _Pressing the SOS button will prompt users to confirm before the message is sent. SOS messages will appear red in the chat, alerting the rest of the network of an emergency at the node that sent it._

<figure>
<img src="https://github.com/user-attachments/assets/3075f72c-de0c-4b66-86d7-fb4d12886d68" width = "80%">
<br>
<figcaption><b>Figure 12 - FloraNet Web Application</b></figcaption>
</figure>
<br>
<br>

[Home](floranet-user-manual)

