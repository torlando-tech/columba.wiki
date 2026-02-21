# About the Contacts Tab

The Contacts tab has two sub-tabs: My Contacts, and Network. 

## My Contacts

You can add contacts by any of the following: 
1. Scanning their Columba contact QR code 
2. Tapping the Star icon in the top right of a conversation or Network card
3. Manually entering (or pasting) an LXMF destination hash

## Network

The network sub-tab is a filterable, searchable list of Reticulum [Announces](https://github.com/markqvist/NomadNet) that Columba has received. 

### What is an Announce? 

Announces are a foundational part of Reticulum networks. In the simplest terms, applications on Reticulum networks periodically announce themselves to the network(s) they're connected to. These announces contain a bit of information about what the application is and what it can do. In Columba's case, it periodically announces that it can receive LXMF messages, and receive LXST voice calls. Along with this announcement is a concise set of instructions (a "destination hash") that other Columba clients can use to reach you. 

In the current build of Columba, the filter options for viewing Announces in the Network sub-tab include: 
1. Node
2. Peer
3. Relay
4. Audio

Nodes are not currently supported in Columba - these are NomadNet page announcements, that you can view with other applications like NomadNet, RBrowser, or MeshChat/MeshChatX

Peers are other LXMF clients - these are the default selection for the filter, and the most relevant announce type for Columba. These are other people you can communicate with, that you have heard announce themselves on the network(s) you're connected to. 

Relays are LXMF [Propagation Nodes](https://github.com/markqvist/LXMF?tab=readme-ov-file#propagation-nodes). These are loosely similar to network attached storage, specifically for LXMF messages. Propagation Nodes store and forward messages for recipients which were not reachable when a message was sent to them. Columba will automatically select a nearby (via number of hops on the network) Propagation Node to set as its designated Propagation Node. Columba calls them "Relays" because "Propagation Node" took up a lot of space on the screen :) 

Audio are other LXST clients announcing themselves - these are how Columba connects to make voice calls. Note: in older builds of Columba, this was the custom Meschat audio destination, which is not supported in Columba. 

### What about this "Interface" section in the filter? 

Reticulum (and thus Columba) tracks which connected [Interface](https://reticulum.network/manual/interfaces.html#configuring-interfaces) a given announce was received on. An interface is simply what transport medium the next given network hop to a destination is. Columba supports BLE, WiFi (via TCP and WLAN automatic discovery), and LoRa via a paired RNode device. 

When connected to one of the global TCP entry points, you may receive a large number of announces via that connected TCP interface. Generally speaking, it may be more interesting or exciting if you hear an announce via a more local interface, like BLE or RNode, so this filter option lets you see just that. Note: you may also elect in the Notification settings to receive notifications if you hear such an announce on BLE or RNode interfaces. 

