# About the Map Tab

The Map tab in Columba displays, if all permissions are granted, your current location and maps around you. It will also display the position of anyone who is actively sharing their location with you. 

### What permissions does Columba need for Maps? 
1. Location - to display your own pin on your own map, or to share your location with others
2. While not a formal Android permission, Columba has a Map Sources setting with a toggle for HTTP via [OpenFreeMap](https://openfreemap.org/) that must be enabled for maps to be fetched from the Internet. Note: a future feature is planned to fetch maps over Reticulum Networks. If this feature is completed, a second toggle will be present in the Map Sources card to enable retrieving maps over Reticulum. 

Any other app you are familiar with which shows you maps downloads them from the Internet in one way or another. Columba is no different (yet). If you do not wish for Columba to connect to the Internet for maps, you should disable this HTTP toggle in the Map Sources card in Settings. 

## Offline Maps 

There is a small button near the bottom right corner of the maps that will take you to the Offline Maps screen. Here, you may download maps for offline use from OpenFreeMap, or import your own map files. These will be saved and used instead of downloading maps from the Internet, when possible.

Filling in the Star icon in the top right of a downloaded map's card in the Offline Maps view will set it as your default/favorite region. This region will be the default viewport when navigating to the maps screen in the event that you have revoked (or never granted) Columba to access your location in the Android settings. 

## Share Location

You may wish to share your location with your family or friends, especially in situations where cell phone service may be unavailable. Sometimes a simple map pin is all you need when separated from your loved ones; a text message or phone call to find each other uses more bandwidth and is less efficient. As they say, a picture says a thousand words. 

To share your location, you may tap the Share Location button on the map screen. This will open a bottom sheet with a list of your Contacts. Select the contact(s) you wish to share your location to, select a Duration to share it for, and then tap Start Sharing. 

Any time your location is being shared, there are two visual indicators of this on the Map: 
1. Near the top of the screen, a "Sharing with 1 person" card will display
2. The "Share Location" button is replaced with "Stop Sharing"

Tapping the Stop Sharing button will immediately stop sharing location, and send a custom LXMF message instructing other Columba clients to remove your pin from their map. Note: only Columba supports this custom message; Sideband and MeshChatX will continue to display your last known location. 

Sharing location with an individual is also accessible via the location pin icon in a conversation view, near the top right. Tapping it will open a bottom sheet with a selectable duration. 

_Location sharing is a feature built in to LXMF, and is thus cross compatible with other LXMF clients which implement telemetry, such as Sideband and MeshChatX. LXMF itself supports sending any arbitrary sensor data, but Columba only implements Location. _

## Sharing with a group

There are two ways to share your location with multiple people in Columba. 
1. Select them individually, either via the Share Location button on the map, or separately in their own Conversations. 
2. Send your location to a Group Tracker, which will in turn forward your location to all other clients connected to the Group Tracker. 

### Group Trackers

Group Trackers (called "Telemetry Collectors" in Sideband) are an advanced feature in Columba. Group Trackers act as a single point of coordination for sharing location among multiple people. Instead of each person in a group individually sending their location to all other members of the group, each member instead sends their location to the Host, who in turn forwards (or serves on request) that location to** everyone else who is connected**. Because of this, it's _**extremely important**_ that you only ever send your location to a group collector that you trust. Group Trackers can also request the location of their group members (on demand or on a set interval), and send that location out to the other group members (on demand, on a set interval, or on request).  

To send your location to a Group Tracker, enable the Share With Group toggle in the Location Sharing card in Settings, and select a Group Host from your contacts. You may also select a time interval to send location updates, or immediately send an update with the "Send Now" button. Additionally, when you have enabled sharing with a Group Tracker, an additional button will be displayed on the map to the left of "Stop Sharing" to immediately send your location to the group tracker. 

### Hosting a Group

Columba may also act as a Group Tracker itself. Enable this with the "Host Group" toggle in the Location Sharing card in settings. Additionally, you must select contacts who are allowed to request group telemetry from you. When acting as a Group Host, an additional button will appear on the Map screen, to the left of the "Share Location" / "Stop Sharing" button, to immediately request location from all group members. 