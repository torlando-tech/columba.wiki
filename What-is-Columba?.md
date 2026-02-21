# What is Columba? 

Columba is an app for communicating freely and privately. It lets you own your own communications infrastructure - with or without the Internet. Whether you are on a modern WiFi network with gigabit speeds, or using a radio link over LoRa at only a few dozen bits per second, Columba connects you to those you care about. There is no signup, no data collection, no central server, no email or phone number required. 

Columba is built for [Reticulum Networks](https://reticulum.network/manual/whatis.html), which provide end to end encryption, forward secrecy, and initiator anonymity. Reticulum forms a mesh network, where any given link or hop in the network can be nearly any transmission medium you can imagine. Columba supports hops over Bluetooth Low Energy (BLE), WiFi (either local WLAN or over the Internet via TCP), and [LoRa](https://en.wikipedia.org/wiki/LoRa) Radios via the [RNode Firmware](https://github.com/markqvist/RNode_Firmware).

## How can I communicate with Columba? 

There are three main modes of communication in Columba:
1. Text messaging, following the Lightweight Extensible Message Format [(LXMF)](https://github.com/markqvist/LXMF) protocol. 
2. Voice calls, following the Lightweight Extensible Signal Transport [(LXST)](https://github.com/markqvist/LXST) protocol.
3. Location sharing, also via LXMF. 

All of these modes are cross-compatible with other LXMF and LXST clients, such as 
- [Sideband](https://github.com/markqvist/sideband)
- [MeshChatX](https://git.quad4.io/RNS-Things/MeshChatX)
- [Reticulum MeshChat](https://github.com/liamcottle/reticulum-meshchat) (LXMF only)
- [NomadNet](https://github.com/markqvist/NomadNet) (LXMF only). 

## How do I get started? 

Columba aims to strike a balance between presenting a clean and simple user interface for newcomers to Reticulum networks, while also providing the tools and settings Reticulum veterans look for. Columba will present first time users with an onboarding flow, which will explain enough to get you up and running. If you want to know more, read on :) 

