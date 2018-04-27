
List of all commands: (**not update according to code**)
### Usable Commands Without Developer Mode:
| Command Name  | Command Arguments | Response Data Structure  |
| :---- | :---- | :---- |
| **GET_CONFIG** | **-** | Config _config_ |
| **GET_OPTIONS** | **-** | Options _options_ |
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
| **RECORD_FOR** | int _deviceId_, long _durationSeconds_ | **-** |
| **GET_LPG_CONCENTRATION** | int _deviceId_ | double _concentration_ |
| **GET_METHANE_CONCENTRATION** | int _deviceId_ | double _concentration_ |
| **GET_ETHANE_CONCENTRATION** | int _deviceId_ | double _concentration_ |
| **GET_PROPANE_CONCENTRATION** | int _deviceId_ | double _concentration_ |
| **GET_CO2_CONCENTRATION** | int _deviceId_ | double _concentration_ |
| **GET_SMOKE_CONCENTRATION** | int _deviceId_ | double _concentration_ |
| **GET_GAS_CONCENTRATION** | int _deviceId_ | double _lpg_, double _methane_, double _ethane_, double _propane_, double _co2_, double _smoke_|
### Database Commands:
| Command Name | Command Arguments | Response Data Structure  | Direction | Description |

###
| **GET_TEMP_DATA** | TimeStamp _first_, TimeStamp _last_, long _resolution_ | int[] _values_ |
| **GET_GAS_DATA** | TimeStamp _first_, TimeStamp _last_, long _resolution_ | int[] _ipgvalues_, int[] _methanevalues_, int[] _ethanevalues_, int[] _propanevalues_, int[] _co2values_, int[] _smokevalues_ |
| **GET_CONSUMPTION_DATA** | TimeStamp _first_, TimeStamp _last_, long _resolution_ | int[] _values_ |
| **UPDATE_CONSUMPTION_DATABASE** | **-** | **-** |
| **ENABLE_DEVELOPER_COMMANDS** | String _devPassword_ | boolean _successfull_ |
| **CREATE_NOTIFICATION** | Notification _notification_ | **-** |

### Usable Commands With Developer Mode:
| Command Name  | Command Arguments | Response Data Structure  |
| :---- | :---- | :---- |
| **SET_CONFIG** | Config _config_ | **-** |
| **SET_TEMPERATURE** | int _deviceId_ | double _temp_ |
| **SET_DISTANE** | int _deviceId_ | double _distance_ |
| **SET_INTRUSION_TIME_STAMP**| int _deviceId_ | TimeStamp _timeStamp_ |
| **SET_BUTTON_STATE** | int _deviceId_ | boolean _state_ |
| **SET_LIGHT_INTENSITY** | int _deviceId_ | double _intensity_ |
| **GET_LIGHT_STATE** | int _deviceId_ | boolean _state_ |
| **GET_FAN_STATE** | int _deviceId_ | boolean _state_ |
| **GET_HEATER_STATE** | int _deviceId_ | boolean _state_ |
| **SET_HEATER_STATE** | int _deviceId_, boolean _state_ | **-** |
| **GET_CAMERA_STATE** | int _deviceId_ | boolean _state_ |
| **GET_CAMERA_IMAGE** | int _deviceId_ | BufferedImage _image_ |


