### Meeting 18.11.15

* send MAS communication study document with references attached, as Word (or otherwise editable)
* make the commit (see adding public key to github, add private key in Eclipse (Prefferences -> SSH)

### Meeting 30.10.15

* evaluate tATAmI code
  * link https://github.com/tATAmI-Project/tATAmI-PC/tree/tATAmI-2/master
  * branch: tATAmI-2/master
  * run with (errors in some packages are ok) tatami.simulation.Boot, then "Create Agents", then "and Start"
    * scenario name is set in BootDefaultArguments
    * run with simpleScenarioE-tATAmI2.xml and simpleScenarioE-tATAmI2-jade.xml
  * see especially CompositeAgent, AgentComponent, messaging package, messaging implementation for websockets (WebSocketMessagingComponent, WebSocketMessagingPlatform), maybe messaging component for Jade (JadeMessagingComponent, JadePlatformLoader)
  * see paper sent by email

### Meeting 15.10.15

**Gabriela**
* state of the art on distributed agent communication, distributed communication methods adequate for agents:
  * name-based addressing
  * mobile agents
  * performance - memory footprint - robustness trade-off

**Cristina**
* see distributed communication protocols and methods (no central server), adequate for mobile devices
* how communication works in Jade-LEAP / Jade-Android (see http://jade.tilab.com/download/add-ons/)

