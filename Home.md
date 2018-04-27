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
List of all commands:
###
| Command Name  | Command Arguments | Response Data Structure  |
| :---- | :---- | :---- |
| **GET_CONFIG** | **-** | Config _config_ |
| **GET_TEMPERATURE** | int _deviceId_ | double _temp_ |
| **GET_DISTANE** | int _deviceId_ | double _distance_ |
| **GET_INTRUSION_TIME_STAMP**| int _deviceId_ | TimeStamp _timeStamp_ |
| **GET_BUTTON_STATE** | int _deviceId_ | boolean _state_ |
| **GET_LIGHT_INTENSITY** | int _deviceId_ | double _intensity_ |
| **SET_LIGHT_STATE** | int _deviceId_, boolean _state_ | **-** |
| **GET_LIGHT_STATE** | int _deviceId_ | boolean _state_ |
| **SET_FAN_STATE** | int _deviceId_, boolean _state_ | **-** |
| **GET_FAN_STATE** | int _deviceId_ | boolean _state_ |
| **GET_HEATER_STATE** | int _deviceId_ | boolean _state_ |
| **SET_HEATER_STATE** | int _deviceId_, boolean _state_ | **-** |
| **GET_CAMERA_STATE** | int _deviceId_ | boolean _state_ |
| **SET_CAMERA_STATE** | int _deviceId_, boolean _state_ | **-** |
| **GET_CAMERA_IMAGE** | int _deviceId_ | BufferedImage _image_ |
| **RECORD_FOR** | int _deviceId_, long _duration_ | **-** |
| **GET_LPG_CONCENTRATION** | int _deviceId_ | double _concentration_ |
| **GET_METHANE_CONCENTRATION** | int _deviceId_ | double _concentration_ |
| **GET_ETHANE_CONCENTRATION** | int _deviceId_ | double _concentration_ |
| **GET_PROPANE_CONCENTRATION** | int _deviceId_ | double _concentration_ |
| **GET_CARBON_MONOXIDE_CONCENTRATION** | int _deviceId_ | double _concentration_ |
| **GET_SMOKE_CONCENTRATION** | int _deviceId_ | double _concentration_ |
| **GET_GAS_CONCENTRATION** | int _deviceId_ | double _lpg_, double _methane_, double _ethane_, double _propane_, double _co2_, double _smoke_|
| **GET_TEMP_DATA** | TimeStamp _first_, TimeStamp _last_, long _resolution_ | int[] _values_ |
| **GET_GAS_DATA** | TimeStamp _first_, TimeStamp _last_, long _resolution_ | int[] _ipgvalues_, int[] _methanevalues_, int[] _ethanevalues_, int[] _propanevalues_, int[] _co2values_, int[] _smokevalues_ |
| **GET_CONSUMPTION_DATA** | TimeStamp _first_, TimeStamp _last_, long _resolution_ | int[] _values_ |
| **UPDATE_CONSUMPTION_DATABASE** | **-** | **-** |
