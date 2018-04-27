# HAS Framework Wiki
HAS Framework will be used as an internal library in HAS Device Application, HAS Desktop Application and HAS Home Emulator Application. This framework will contain the basic classes necessary for writing these aplications. This wiki page contains the information needed in order to understand and develop these programs.

## Structure
### Configuration
When the device boots up first thing it will do is to search for configuration file called _SystemConfig.json_. This file will be the representation of the home and the devices in it. This file will be represented as a [Config](https://github.com/Bombar4545/HAS-Framework/blob/master/src/com/has/base/Config.java) object. It will contain all the devices and rooms. 
### Networking
Another thing to do is search for a client application that has the right handshake (it is required to be logged in to google account) for a secure connection. This is achieved by [NetworkConnection](https://github.com/Bombar4545/HAS-Framework/blob/master/src/com/has/network/NetworkConnection.java) and [NetworkConnectionFactory](https://github.com/Bombar4545/HAS-Framework/blob/master/src/com/has/network/NetworkConnectionFactory.java).
###
To connect to server as a client:
### 
`NetworkConnection clientSideConnection = NetworkConnectionFactory.createConnectionToServer();`
###
To create a server and wait for a client to connect:
###
`NetworkConnection serverSideConnection = NetworkConnectionFactory.waitForClientConnection();`
### Commands
Commands are used for getting a specific data or executing a function with arguments. A Command object can be constructed by [Command](https://github.com/Bombar4545/HAS-Framework/blob/master/src/com/has/base/Command.java)'s constructor or by [CommandFactory](). Command objects can also fetched or send through network and for that purpose [NetworkConnection](https://github.com/Bombar4545/HAS-Framework/blob/master/src/com/has/network/NetworkConnection.java) objects are used.
###
Possible ways of constructing commands:
###
`Command turnOffTheKitchenLight = CommandFactory.changeLightState( int:deviceId, boolean:state );` 
###
`Command turnOffTheKitchenLight = new Command( CommandName:commandName, DataContainer:arguments );`
###
List of all commands ( Name of the command, Arguments, Return ):
* GET_CONFIG, (  ), ( Config:configObject )
* GET_TEMPERATURE, ( int:deviceId ), ( double:temp )
// Work on process
