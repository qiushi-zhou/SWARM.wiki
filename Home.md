# SWARM Management Instructions

## Overview
The program is made up of three main components with relative configuration files:
- Cameras. Config File: `CamerasConfig.yaml`
- People Graph and tracking. File: `BehaviourConfig.yaml`
- Arduino. Config File: `ArduinoConfig.yaml`

### How to run
- Main Program: From the top bar near the 'play' button, select 'main' and press play
- Movements testing program:  From the top bar near the 'play' button, select 'serial_testing' and press play

### How to stop
- Preferred: Press the "stop" button multiple times (to make sure all background activites are stopped)
- OR: Press CTRL+C on the keyboard while on the console


## Flows
### Main Program
1. When the program starts it immediately reads the configuration files and initializes the three main components:
    - Cameras initialization
    - Behavior initialization
    - Arduino initialization
    1a. If the Arduino cannot be found on the predefined COM port `COM4` the program will present the user with a list of available COM ports to try
        ```console
        MACHINE NOT OPERATIONAL
        Initializing Arduino...
        
        Select Arduino port:
        -1: Leave Arduino disconnected (debug)
        0: COM3
        ```
    Just type the choice's number and press Enter
2. The program will then open a window to display the cameras with the openpose visualization overlayed. There is also some debugging information to easily diagnose any issue with the machine, with Arduino or with the behaviors management
3. The general loop works roughly this way:
    - Update the status of Arduino to make sure it's active and ready to receive commands
    - Track people's location and poses:
        - The center of a person is the centroid of the bounding box, it usually falls around the hips of each person
    - Update the graph representing people' locations and movements according to people's location on the screeb
        - Update the number of people in the scene
        - The distance between each pair of people
        - The number of detected groups according to an edge threshold
        - The distance of each person from the machine
        - Each camera has its own graph, edge threshold and machine's position - this is to ensure that the program works with an arbitrary number of cameras
    - Update the moving average values:
        - To avoid spikes in values due to the unreliable tracking, the data is smoothed across 60 frames (roughly 2-3 seconds of data). So it will take around that amount time for changes in the crowd to potentially trigger a movement
    - Update the current action according to each behavior's parameters:
        - A behavior has to meet ALL **enabled** parameters to be triggered
        - Even if all parameters' criteria are met, the behavior it will NOT run if `enabled` is set to `true` in the configuration file
        - Even if all criteria are met and the behavior is enabled, it will not run if the behavior `type` does not match the current machine's behavior type
    - 

### Movements testing program
1. When the program starts it will try to initialize the Arduino on the predefined COM port
    1a. If the Arduino cannot be found on the predefined COM port `COM4` the program will present the user with a list of available COM ports to try
    ```console
    MACHINE NOT OPERATIONAL
    Initializing Arduino...
    
    Select Arduino port:
    -1: Leave Arduino disconnected (debug)
    0: COM3
    ```
    Just type the choice's number and press Enter
2. The user is then presented with a helper menu and a  list of options to choose from:
    ```console
    Select a command to send:
    0 - breathe   :$run,breathe,0#
    1 - undulate  :$run,undulate,0#
    2 - glitch    :$run,glitch,0#
    3 - quiver    :$run,quiver,0#
    4 - default   :$run,default,0#
    5 - stop      :$stop#
    6 - runcomp   :$run,runcomp,0#
    
    a - all in a loop
    
    u - update arduino's status
    q - exit
    Update: AUTO
    ```
    Same as before: type the choice's number and press Enter
3. When the Arduino sends back the "movement completed" feedback, the program will prompt the user with the above menu
4. Run all the tests you need and either

## Machine's Actions
The machine has 5 predefined behaviors:
- Default
- Breathe
- Undulate
- Quiver
- Glitch

The configuration file to edit is `BehaviorConfig.yaml`.

Each of these "behaviors" can be enabled or disabled by changing one line. For instance, let's say we want to disable the movement 'Undulate'
```yaml
  - name: quiver
    enabled: true # Change this to false to disable this behavior
    type: lite
    arduino_command: quiver
    parameters: ...
```
It is as simple as changing the line `enabled: true` to `enabled: false`.

### Parameters
Each movement can be triggered according to one or more parameters, when **all** the _enabled_ parameters' criteria are met. Each parameter can be enabled and disabled and its parameters range changed by editing the file, similar to the behavior itself:

```yaml
  - name: quiver
    enabled: true
    type: lite
    arduino_command: quiver
    parameters:
      time:
        enabled: false
        timeout: 600 # run every 10 minutes
      people:
        enabled: true
        min: 30
        max: 200
      groups:
        enabled: false
        min: 0
        max: 0
```

#### Parameters Description
Except for the `time` parameter, all other parameters are averaged across multiple frames. The size of the buffer used to average the frames' data can be changed by editing the first line of `BehaviorConfig.yaml`:
```yaml
buffer_size: 60 # number of frames to average
current_behavior_type: lite
behaviors: ...
```
- `time`: The movement will run every `n` seconds, this has the priority over any other parameter
- `people`: The average number of people detected by all the cameras
- `groups`: The number of groups detected by all cameras. A group is a separated group of nodes in the graph, you can change the threshold distance after which people will not be 'linked' together. The value to be changed is in `CamerasConfig.yaml` `group_distance_threshold: 80 #px`
- `people_in_groups_ratio`: The ratio of how many people are in groups or on their own
- `avg_distance_between_people`: The average distance between people in each camera's graph
- `avg_distance_from_machine`: The average distance of people from the machine. The machine position on screen depends on the camera and can be changed by editing the file `CamerasConfig.yaml` `origin: { x: 0, y: 0}`

### Normal and Lite modes
Two behavior types are provided:
- `normal`: This mode enables all the behaviors
- `lite`: This mode only runs movements that are deemed safe to be run often and that are unlikely to cause mechanical issues

The general behavior mode enabled can be set at the top of `BehaviorConfig.yaml`:
```yaml
buffer_size: 60 # number of frames to average
current_behavior_type: lite # Change this to `normal`
behaviors: ...
```

Each behavior has a type set as well. Behaviors whose type is `lite` will only run when the general behavior type is `lite`:
```yaml
  - name: undulate
    enabled: true # The behavior will NOT run if the type does not match, even if it's enabled!
    type: normal # Change this to Lite to avoid running this movement 
    arduino_command: undulate
```

Keep in mind that even if a behavior is `enabled` it** will not run ** if the behavior type does not match the general one. To keep it short: The behavior type has the precedence over the individual behavior's enabled state.

## Change Working Hours
To avoid having the machine running outside of working hours, we can set the time frame between which the machine will be actually moving.
Keep in mind that the **program will still be running** the only difference is that **Arduino commands will not be sent when outside of working hours**.

The time frame can be changed in `ArduinoConfig.yaml`:

```yaml
working_hours:
    from: "10:45" # 24hrs
    to:  "21:00" # 42hrs
```
