## :zap: Goals disertație

* complete, documented and adequately described implementation of the WebSocketCommunicationPlatform, offering mobility and communication services to tATAmI agents
* Android version of tATAmI (basically, Android interface for agents), for which WebSocket communication is very useful
* performance evaluation of the communication platform
 * message round trip time (over various numbers of nodes and node types)
 * deployment and testing in AmILab, ideally with an AmI-oriented demonstrative application, including mobile devices
 * comparison with results from the same scenarios, but using Jade, and with results from an application impemented in Jade, but doing more or less the same thing
 * ideally, comparison with another platform, e.g. Jiac

* Thesis will contain:
 * an introduction into tATAmI and how we want it to be a competitive agent deployment platform
 * a comprehensive state of the art in the field of MAS deployment platforms, with advantages and disadvantages, resulting from hands-on experience with the platforms
 * a detailed description of the tATAmI platform, how it starts, how agents work, how to integrate new functionality, etc (diagrams, examples, etc). This also helps tATAmI by making it better documented and therefore more visible
 * a detailed description of the structure and implementation of the WebSocketCommunicationPlatform
 * many graphs and tables demonstrating the performance of the implementation

* it is a Research subject because it advances the field of MAS engineering by providing tATAmI with the means to communicate and transfer agents via other methods than Jade, hopefully with better performance, or the same performance but improved flexibility. This is good because the field of MAS is still open to new MAS implementations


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