## Semester 3

* **2 dec:** working mobility between two hosts (no file saving).

## Research target for semester 2

* [local] network communication
 * have a working web socket messaging structure
  * works on multiple machines
* deployment on Android
* deployment in AmILab
* alternate: HTML5-based Agent GUI for both PC & Android


## Research target for semester 1

* local network communication
 * tatami.centralized.CentralizedPlatform -- uses a centralized WebSocket server
  * the server machine is identified by not having `mainHost` configured in the scenario `config` element
  * other machines have scenario files in which `mainHost` is specified
 * communication is done using tatami.centralized.WebSocketMessagingComponent
 * scenarios should be placed in scenario.examples.centralized

* [maybe] deployment of the platform on Android
 * use the same sources for core classes on both projects
 * the CentralizedPlatform only runs as client on the Android implementation