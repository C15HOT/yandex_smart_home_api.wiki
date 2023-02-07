# YandexSession class description
This section describes the functional modules of the application and the classes (Activity) that they consist of.

## YandexSession

The main class interacting with Yandex smart speakers with Alice

When instantiating, you must specify the following parameters:
* login - yandex.ru account login
* password - yandex.ru account login
* station_id - your smart speaker id

### Usage
```python
from devices import YandexSession

session = YandexSession(login='', 
                        password='', 
                        station_id='')
```

All control of the smart speaker is carried out using scenarios. You can obtain default and added scenarios using the method:


```python
my_station.add_scenario(scenario_name='',
                        activation_command='',
                        instance='',
                        value='')
```
scenario_name - script name activation_command - voice command for script activation in Alice instance - takes the
values of:

'text _ action '- to perform the action specified in the value

'phrase _ action '- to voice the text specified in the value

value - action or phrase depending on the instance type

To update the script, use the method:

```python
my_station.update_scenario(scenario_id='',
                           scenario_name='',
                           activation_command='',
                           instance='',
                           value='')
```

To execute the script, use the method:

```python
my_station.exec_scenario(scenario_id='')
```

To delete a script, use the method:

```python
my_station.delete_scenario(scenario_id='')
```


All actions for asynchronous YandexSessionAsync is similar except that these methods must be used asynchronously. In addition, the use of a session
is different when using an asynchronous class, so you must call the asynchronous authorization method before executing
methods:

```python
my_station.authorize()
```

#### Examples

###### Create and execute scenario

```python
from asyncio import get_event_loop
loop = get_event_loop()

ys = YandexSessionAsync(login='login', password='password', station_id='3333333-0700-4e50-a82d-999d9999v9999')

loop.run_until_complete(ys.authorize())
loop.run_until_complete(ys.add_scenario(scenario_name='purifer',
                       activation_command='purifer',
                       instance='text_action',
                       value='выключи очиститель воздуха'))
scenarios = loop.run_until_complete(ys.get_scenarios())
scenario_id = [scenario['id'] for scenario in scenarios if scenario['name'] == 'purifer'][0]
loop.run_until_complete(ys.exec_scenario(scenario_id=scenario_id))
loop.run_until_complete(ys.delete_scenario(scenario_id=scenario_id))

