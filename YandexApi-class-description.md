# YandexApi class description
This section describes the functional modules of the application and the classes (Activity) that they consist of.

## YandexApi
The main class interacting with the software device management protocol of Yandex.

When instantiating, you must specify the following parameters:

client_token - user token received by [instruction](https://yandex.ru/dev/id/doc/dg/oauth/concepts/about.html)

### Usage
```python
from api import YandexApi

api = YandexApi(client_token=client_token)
```
### Basic Methods
###### The following methods allow you to work directly with the Yandex API if necessary
----
#### get_smart_home_info()
```python
get_smart_home_info()
```
A method to get information about a user's smart home.

<details><summary>Return following JSON</summary>

    "status": "ok",
    "request_id": String,
    "rooms": [{
            "id": String,
            "name": String,
            "household_id": String,
            "devices": [String]
        },
        {
            "id": String,
            "name": String,
            "household_id": String,
            "devices": [String]
        }
    ],
    "groups": [{
        "id": String,
        "name": String,
        "aliases": [String],
        "household_id": String,
        "type": "devices.types.{type}",
        "devices": [String],
        "capabilities": [{
                "retrievable": Boolean,
                "type": "devices.capabilities.{capability}",
                "parameters": {},
                "state": {}
            },
            {
                "retrievable": Boolean,
                "type": "devices.capabilities.{capability}",
                "parameters": {},
                "state": {}
            }
        ]
    }],
    "devices": [{
            "id": String,
            "name": String,
            "aliases": [String],
            "type": "devices.types.{type}",
            "external_id": String,
            "skill_id": String,
            "household_id": String,
            "room": String,
            "groups": [String],
            "capabilities": [{
                    "reportable": Boolean,
                    "retrievable": Boolean,
                    "type": "devices.capabilities.{capability}",
                    "parameters": {},
                    "state": {},
                    "last_updated": Float
                },
                {
                    "reportable": Boolean,
                    "retrievable": Boolean,
                    "type": "devices.capabilities.{capability}",
                    "parameters": {},
                    "state": {},
                    "last_updated": Float
                }
            ],
            "properties": []
        },
        {
            "id": String,
            "name": String,
            "aliases": [String],
            "type": "devices.types.{type}",
            "external_id": String,
            "skill_id": String,
            "household_id": String,
            "room": String,
            "groups": [String],
            "capabilities": [{
                    "reportable": Boolean,
                    "retrievable": Boolean,
                    "type": "devices.capabilities.{capability}",
                    "parameters": {},
                    "state": {},
                    "last_updated": Float
                },
                {
                    "reportable": Boolean,
                    "retrievable": Boolean,
                    "type": "devices.capabilities.{capability}",
                    "parameters": {},
                    "state": {},
                    "last_updated": Float
                }
            ],
            "properties": []
        }
    ],
    "scenarios": [{
            "id": String,
            "name": String,
            "is_active": Boolean
        },
        {
            "id": String,
            "name": String,
            "is_active": Boolean
        }
    ],
    "households": [{
        "id": String,
        "name": String
    }]



</details> 

#### get_device_info
```python
get_device_info(device_id='')
```
A method to get information about a device.

Input data:
```python
device_id: str
```

<details><summary>Return following JSON</summary>

    "status": "ok",
	"request_id": String,
	"id": String,
	"name": String,
	"aliases": [String],
	"type": "devices.types.{type}",
	"state": String,
	"groups": [String],
	"room": String,
	"external_id": String,
	"skill_id": String,
	"capabilities": [{
			"retrievable": Boolean,
			"type": "devices.capabilities.{capability}",
			"parameters": {},
			"state": {},
			"last_updated": Float
		},
		{
			"retrievable": Boolean,
			"type": "devices.capabilities.{capability}",
			"parameters": {},
			"state": {},
			"last_updated": Float
		}
	],
	"properties": [{
			"retrievable": Boolean,
			"type": "devices.properties.{property}",
			"parameters": {},
			"state": {},
			"last_updated": Float
        },
        {
			"retrievable": Boolean,
			"type": "devices.properties.{property}",
			"parameters": {},
			"state": {},
			"last_updated": Float
        }
    ]
</details> 

#### get_group_info()
```python
get_group_info(group_id='')
```

A method to get information about a group.

Input data:
```python
group_id: str
```
<details><summary>Return following JSON</summary>

	"status": "ok",
	"request_id": String,
	"id": String,
	"name": String,
	"aliases": [String],
	"type": "devices.types.{type}",
	"state": "online",
	"capabilities": [{
			"retrievable": Boolean,
			"type": "devices.capabilities.{capability}",
			"parameters": {},
			"state": {}
		},
		{
			"retrievable": Boolean,
			"type": "devices.capabilities.{capability}",
			"parameters": {},
			"state": {}
		}
	],
	"devices": [{
			"id": String,
			"name": String,
			"type": "devices.types.{type}"
		},
		{
			"id": String,
			"name": String,
			"type": "devices.types.{type}"
		}
	]

</details> 

#### devices_action()

```python
devices_action(device_id='', actions=List[Dict])
```

A method to A method to manage devices.

Input data:
```python
device_id: str
actions: List[Capabilities]
```
You can use ready-made Capabilities objects or pass your capability to parameter with [following structure](https://yandex.ru/dev/dialogs/smart-home/doc/concepts/capability-types.html).


<details><summary>Return following JSON</summary>

     "status": "ok",
    "request_id": String,
    "devic "status": "ok",
    "request_id": String,
    "devices": [{
      "id": String,
      "capabilities": [{
         "type": "devices.capabilities.{capability}",
         "state": {
            "instance": String,
            "action_result": {
               "status": String;
            }
         }
      }]
   }]es": [{
      "id": String,
      "capabilities": [{
         "type": "devices.capabilities.{capability}",
         "state": {
            "instance": String,
            "action_result": {
               "status": String;
            }
         }
      }]
   }]

</details> 

#### delete_device()

```python
delete_device(device_id='')
```

A method to A method to delete devices.

Input data:
```python
device_id: str
```


<details><summary>Return following JSON</summary>

    "request_id": String,
    "status": "ok"

</details> 


#### group_action()

```python
group_action(group_id='')
```

Managing device group capabilities

Input data:
```python
group_id: str
data: dict

data format:

    "actions": [
        {
            "type": "devices.capabilities.{capability}",
            "state": {}
        }
    ]


```
<details><summary>Return following JSON</summary>

    "status": "ok",
    "request_id": String,
    "devices": [{
      "id": String,
      "capabilities": [{
        "type": String,
        "state": {
          "instance": String,
          "action_result": {
            "status": String
          }
        }
      }]
    },
    {
      "id": String,
      "capabilities": [{
        "type": String,
        "state": {
          "instance": String,
          "action_result": {
            "status": String
          }
        }
      }]
    }
  ]

</details> 

#### scenario_action()

```python
scenario_action(scenario_id='')
```

Execute scenario

Input data:
```python
scenario_id: str

```

<details><summary>Return following JSON</summary>

    "request_id": String,
    "status": "ok"

</details> 

### Device methods

###### You can create device instances by specifying a device ID. This way you will get access to the methods available for this device.

The following devices are currently supported:
* Purifer
* Vacuum cleaner
* Light
* TVOC sensor

###### Devices not supported in the current version of the library can be managed using the Basic methods described above
----

#### Basic device methods
###### These methods are common to all device types

##### set_id()

```python
my_purifer = api.purifer.set_id(device_id='')
my_light = api.light.set_id(device_id='')
my_vacuum_cleaner= api.vacuum_cleaner.set_id(device_id='')
my_tvoc= api.tvoc.set_id(device_id='')
```
A method to set device id in device instance

Input data:
```python
device_id: str
```

##### info()

```python
my_purifer.info()
```
A method to get info about device


<details><summary>Return following JSON</summary>

    "status": "ok",
	"request_id": String,
	"id": String,
	"name": String,
	"aliases": [String],
	"type": "devices.types.{type}",
	"state": String,
	"groups": [String],
	"room": String,
	"external_id": String,
	"skill_id": String,
	"capabilities": [{
			"retrievable": Boolean,
			"type": "devices.capabilities.{capability}",
			"parameters": {},
			"state": {},
			"last_updated": Float
		},
		{
			"retrievable": Boolean,
			"type": "devices.capabilities.{capability}",
			"parameters": {},
			"state": {},
			"last_updated": Float
		}
	],
	"properties": [{
			"retrievable": Boolean,
			"type": "devices.properties.{property}",
			"parameters": {},
			"state": {},
			"last_updated": Float
        },
        {
			"retrievable": Boolean,
			"type": "devices.properties.{property}",
			"parameters": {},
			"state": {},
			"last_updated": Float
        }
    ]
</details> 


##### get_properties()

```python
my_purifer.get_properties()
```
A method to get device properties

<details><summary>Return following JSON</summary>

                        "properties": [{
			"retrievable": Boolean,
			"type": "devices.properties.{property}",
			"parameters": {},
			"state": {},
			"last_updated": Float
                          },
                         {
			"retrievable": Boolean,
			"type": "devices.properties.{property}",
			"parameters": {},
			"state": {},
			"last_updated": Float
                         }
                          ]
</details> 


##### get_capabitilies()

```python
my_purifer.get_capabitilies()
```
A method to get device capabitilies

<details><summary>Return following JSON</summary>

                    "capabilities": [{
			"retrievable": Boolean,
			"type": "devices.capabilities.{capability}",
			"parameters": {},
			"state": {},
			"last_updated": Float
		        },
		        {
			"retrievable": Boolean,
			"type": "devices.capabilities.{capability}",
			"parameters": {},
			"state": {},
			"last_updated": Float
		         }
	                 ]
</details> 

#### Device-specific methods
###### These methods are device-specific

##### on_off()

```python
my_purifer.on_off(value=True)
```

Input data:
```python
value: bool
```
A method to on/off device 


Available for:
* Purifer
* Vacuum cleaner
* Light

##### toggle()

```python
my_vacuum_cleaner.toggle(value=True)
```

Input data:
```python
value: bool
```

Controls device settings that can only be in one of two states. For example, buttons, toggle switches and similar controls that enable or disable any additional device function.


Available for:
* Vacuum cleaner
* Light

##### mode()

```python
my_vacuum_cleaner.mode(value='turbo')
```

Input data:
```python
value: str
```

Switching of device operation modes

Available for:
* Vacuum cleaner

##### range()

```python
my_light.range(value=100)
```

Input data:
```python
value: float
```

Manage device settings that have a range of

Available for:
* Light

##### color_setting_hsv()

```python
my_light.color_setting_hsv(value={'h': 100,
                                   's': 100,
                                     'v': 100})
```

Input data:
```python
value: dict
```

Color management for luminous elements in the device

Available for:
* Light


##### color_setting_rgb()

```python
my_light.color_setting_rgb(value=14210514)
```

Input data:
```python
value: int
```

Color management for luminous elements in the device

Available for:
* Light

##### color_setting_temp()

```python
my_light.color_setting_temp(value=6500)
```

Input data:
```python
value: int
```

Color management for luminous elements in the device

Available for:
* Light

##### color_setting_scene()

```python
my_light.color_setting_scene(value='party')
```

Input data:
```python
value: str
```

Color management for luminous elements in the device

Available for:
* Light

