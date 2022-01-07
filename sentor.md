
<h1> <img src="https://github.com/LCAS/sentor/wiki/images/Eye-of-Horus.png"
  width="128"
  height="128"
  style="float:right;">
    Sentor: A ROS messages monitoring node

Continuously monitor topic messages. Send warnings and execute other processes when certain conditions on the messages are satisfied.

## Launch

Example launch command:

```sh
roslaunch sentor sentor.launch config_file:=$(rospack find sentor)/config/execute.yaml
```
It is possible to pass a list of config files to sentor:
```sh
roslaunch sentor sentor.launch config_file:=$(rospack find sentor)/config/config_1.yaml,$(rospack find sentor)/config/config_2.yaml
```
Sentor will concatenate these into a single config.


## Basic Config

The config file contains the list of topics to be monitored and the definition, for each, of when we want to be alerted.

```yaml
- name : '/virtual_bumper_event'
  signal_lambdas :
    - expression: 'lambda msg : msg.freeRunStarted == True'

- name : '/diagnostics_toplevel_state'
  signal_when : 'not published'
  signal_lambdas :
    - expression: 'lambda msg : msg.level == 1'
    - expression: 'lambda msg : msg.level == 2'
  timeout : 3

- name : '/interface/buttonPressedWhileDisabled'
  signal_when : 'published'
```
- **name**: is the name of the topic to monitor
- **signal_when**: optional, can be either 'not published' or 'published'. Respectively, it will send a warning when the topic is not published or when it is.
- **signal_lambdas**: optional, it's a list of (pythonic) lambda expressions such that when they are satisfied a warning is sent.
- **timeout**: optional (default=0.1), amount of time (in seconds) for which any condition (`signal_when` or lambda) in this monitor has to be satisfied before sending the warning.


## Extended Config

The config file can also contain, for each monitored topic, an optional list of processes to be executed when a condition (`signal_when` or lambda) is satisfied. Additionally, these conditions can be modulated by a number of arguments.

```yaml 
- name: "/current_node"
  signal_lambdas:
  - expression: "lambda msg: msg.data == 't1-r1-c1'"
    safety_critical: True
    process_indices: [0,1,2,3,4,5,6]
    repeat_exec: False
    tags: ["navigation"]
    when_published: False
  - expression: CustomLambda
    file: CustomLambdaExample
    package: sentor
    safety_critical: False
    process_indices: [7,8,9,10,11,12,13,14]
    repeat_exec: False
    tags: ["navigation"]
    when_published: False
  execute:
  - log:
      message: "Navigating away from {}"
      level: warn
      msg_args:
      - "msg.data"
  - action:
      verbose: True
      namespace: "/topological_navigation"
      package: "topological_navigation"
      action_spec: "GotoNodeAction"
      wait: False
      goal_args:
      -  "goal.target = 't1-r1-c2'"
  - reconf:
      verbose: True
      params:
      - namespace: row_detector
        name: position_error_threshold
        value: -1
  - log:
      message: "Row detection disabled"
      level: warn
  - shell:
      verbose: True
      cmd_args:
      - "cowsay"
      - "moo"
  - shell:
      verbose: True
      shell_features: True
      cmd_args: "cd $HOME; touch test_sentor.txt"
  - custom:
      verbose: True
      name: CustomProcess
      file: CustomProcessExample
      package: sentor
      init_args: 
      - "sentor custom process says Hello World! at initialisation"
      run_args: 
      - "sentor custom process says Hello World! at runtime"
  - reconf:
      verbose: True
      params:
      - namespace: row_detector
        name: position_error_threshold
        value: "_default"
  - log:
      message: "Row detection enabled"
      level: info
  - call:
      verbose: True
      service_name: "/sentor/set_safety_tag"
      timeout: 2.0
      service_args:
      -  "req.data = True"
  - log:
      message: "Teleporting the robot"
      level: info
  - call:
      verbose: True
      service_name: "/gazebo/set_model_state"
      timeout: 2.0
      service_args:
      -  "req.model_state.model_name = 'thorvald_ii'"
      -  "req.model_state.pose.position.x = 18.0"
      -  "req.model_state.pose.position.y = -7.0"
      -  "req.model_state.pose.orientation.w = 1.0"
  - sleep:
      verbose: True
      duration: 3.0
  - log:
      message: "Relocalising the robot"
      level: info
  - publish:
      verbose: True
      topic_name: "/initialpose"
      topic_latched: False
      topic_args:
      -  "msg.header.frame_id = '/map'"
      -  "msg.pose.pose.position.x = 18.0"
      -  "msg.pose.pose.position.y = -7.0"
      -  "msg.pose.pose.orientation.w = 1.0"
  timeout: 0.1
  default_notifications: True
  include: True                  


- name: "/gps/fix"
  signal_when:
    condition: "not published"
    timeout: 3.0
    safety_critical: True
    process_indices: [0]
    tags: ["GPS", "400"]
  signal_lambdas:
    - expression: "lambda msg : msg.status.status < 2"
      timeout: 10.0
      safety_critical: True
      process_indices: [1]
      tags: ["GPS", "401"]
  execute:
  - log:
      message: "GPS data not seen for 3 seconds!"
      level: error
  - log:
      message: "GPS status < 2 for 10 seconds. Lost corrections."
      level: error
  default_notifications: False
  include: False 

```

***Top-level arguments***:

- **name** (*str*): is the name of the topic to monitor
- **signal_when** (*str* or *dict*): optional, can be a string 'not published' or a string 'published' or a dictionary containing additional arguments that modulate how the condition is processed (see section 'signal_when').
- **signal_lambdas** (*list*): optional, a list of dictionaries, where each dictionary sets the lambda expression as well as a number of other arguments that modulate how the condition is processed. See section 'signal lambda', which describes the arguments found in each dictionary.
- **timeout** (*float*): optional (default=0.1), amount of time (in seconds) for which any condition in this monitor has to be satisfied before sending the warning/executing processes.
- **default_notifications** (*bool*):  optional (default=True), setting this to False will turn off the default warnings given when a condition is satisfied.
- **execute** (*list*): optional, a list of dictionaries, where each dictionary sets a process to execute if a condition is satisfied. See section 'execute'. 
- **rate** (*float*): optional, throttle the topic to have this rate. Sentor monitors a throttled version `/sentor/monitoring/[thread_number]/[name]` of the topic. For use when monitoring topics with rates that are       too high for sentor to process properly.
- **N** (*int*): optional, process every *nth* message.
- **include** (*bool*):  optional (default=True), include this monitor (or not).


***signal_when***:

- **condition** (*str*): can be either 'not published' or 'published'. 
- **timeout** (*float*): optional, amount of time (in seconds) for which *this* condition has to be satisfied before sending the warning/executing processes. Overrides the top-level `timeout` argument for this condition.
- **default_notifications** (*bool*):  optional (default=True), setting this to False will turn off the default warnings given when *this* condition is satisfied. Overrides the top-level `default_notifications` argument for this condition.
- **N** (*int*): optional, process every *nth* message for the monitoring of *this* condition. Overrides the top-level `N` argument for this condition.
- **safety_critical** (*bool*): optional (default=False), tag this condition as safety critical (or not). See section 'Safety Critical Conditions'.
- **autonomy_critical** (*bool*): optional (default=False), tag this condition as autonomy critical (or not). See section 'Autonomy Critical Conditions'.
- **process_indices** (*list*): optional, a list of integers, where each is an index of a process listed under `execute`.  That subset of processes will be executed in order when the condition is satisfied. If this argument is omitted then all processes listed under `execute` will be executed in order when the condition is satisfied.
- **repeat_exec** (*bool*): optional (default=False), default behaviour is to execute processes once after the condition has been satisfied for `timeout` seconds.  They will not execute again until a change occurs (i.e. the condition becomes unsatisfied, then satisfied again). If `repeat_exec` is set to True then processes will be executed every `timeout` seconds whilst the condition is satisfied.
- **tags** (*list*): optional, a list of strings, published onto the `/sentor/monitors` topic. See section 'Topics'.


***signal lambda***:

- **expression** (*str*): the lambda expression. This can be a standard lambda expression of the form `lambda msg: f(msg)`(where the function `f` is specified explicitly in the expression) or it can be a custom expression, which is the name of a method imported from a python file. In the latter case the name of the file and the package in which it is located *must* be specified (see the next two arguments below). If a file and package is specified, then a custom lambda is assumed. You can use the python packages `math` and `numpy` in your standard lambda expressions. 
- **file** (*str*): required if using a custom lambda, the name of the python file (without the `.py` extension) from which the custom lambda (specified in the argument above) is imported.
- **package** (*str*): required if using a custom lambda, the package in which the python file (specified in the argument above) is located.
- **when_published** (*bool*): optional (default=False), setting this to True will ensure that the condition can be satisfied (for `timeout` seconds) only if the topic is currently being published. 
- **timeout, default_notifications, N, safety_critical, autonomy_critical, process_indices, repeat_exec, tags**: as for the `signal_when` condition.


***execute***:

- **call** (*dict*): optional, call a rosservice. See section 'call'.
- **publish** (*dict*): optional, publish to a rostopic. See section 'publish'.
- **action** (*dict*): optional, send a goal for an actionlib action. See section 'action'.
- **sleep** (*dict*): optional, sleep the thread that has executed this process. See section 'sleep'.
- **shell** (*dict*): optional, execute a shell command. See section 'shell'.
- **log** (*dict*):  optional, ros log a message. See section 'log'.
- **reconf** (*dict*): optional, dynamically reconfigure parameters. See section 'reconf'.
- **lock_acquire**: optional, apply a threading lock.
- **lock_release**: optional, release a threading lock.
- **custom** (*dict*): optional, execute a custom process. See section 'custom'.


***call***:

- **service_name** (*str*): the name of the service you are calling. The service name can be an environment variable or a ros parameter.
- **service_args** (*list*): a list of strings, where each is a service argument specified in the service's request class. Each argument must be prefixed by `req.`
- **timeout** (*float*): optional (default=1.0), service timeout.
 

***publish***:

- **topic_name** (*str*): the name of the topic you are publishing to. The topic name can be an environment variable or a ros parameter.
- **topic_latched** (*bool*): optional (default=False), boolean specifying whether you are latching the topic (or not).
- **topic_args** (*list*): a list of strings, where each is a topic argument specified in the topic's message class. Each argument must be prefixed by `msg.`
 

***action***:

- **namespace** (*str*): the namespace of the action.
- **package** (*str*): the package from which the action specification is retrieved. Specifically the action specification is retrieved from `package.msg`. 
- **action_spec** (*str*): the action specification.
- **goal_args** (*list*): a list of strings, where each is a goal argument specified in the action specification's goal class. Each argument must be prefixed by `goal.`
- **wait** (*bool*): optional (default=False), boolean specifying whether to wait for the goal to be completed (or not) before executing the next process.


***sleep***:

- **duration** (*float*): sleep the thread that has executed this process for `duration` seconds.


***shell***:
- **shell_features** (*bool*): optional (default=False), if to activate the shell features (allowing the use of env variables and concatenation of multiple commands)
- **cmd_args** (*list* or *string*): if *shell_features=False*: a list of strings, where each is a shell command component. If *shell_features=True*: a string with the shell command to launch.


***log***:

- **message** (*str*): the message that you are logging, which is always prefixed by 'CUSTOM MSG: '. This message is published on the topic `/sentor/event` (see section 'Topics'). 
- **level** (*str*): the log level. Can be 'info', 'warn' or 'error'.
- **msg_args** (*list*): optional, a list of strings, where each is an argument on the topic's message that can be included in the logged message. Use `{}` as in order place holders for the arguments in the logged message. You can use the python packages `math` and `numpy` in your arguments. 

***reconf***:

- **params** (*list*): a list of dictionaries, where each sets a parameter to dynamically reconfigure. See section 'param' below, which describes the arguments found in each dictionary.


***param***:

- **namespace** (*str*): the namespace of the parameter.
- **name** (*str*): the name of the parameter.
- **value**: the reconfigured value of the parameter. Set to '_default' to reconfigure the parameter back to its original state.


***custom***:

- **name** (*str*): the name of the class which is the pythonic implementation of the custom process. An instance of the class will be created at initialisation and its `run` method will be called at runtime (i.e. when the condition is satisfied). Thus your custom process *must* include a `run` method.
- **file** (*str*): the name of the python file (without the `.py` extension) from which the custom process (specified in the argument above) is imported. 
- **package** (*str*): the package in which the python file (specified in the argument above) is located.
- **init_args** (*list*): optional, a list of positional arguments supplied to the custom process at initialisation.
- **run_args** (*list*): optional, a list of positional arguments supplied to the custom process at runtime.


The processes `call`, `publish`, `action`, `sleep`, `shell`, `reconf` and `custom` also have an optional **verbose** argument (default=False). By default sentor will limit notifications from these processes to the notification of errors only. If`verbose` is set to True then additional notifications are sent when the process has executed successfully, which include the arguments used to configure the process.


## Safety Critical Conditions

Each condition in a topic monitor can be tagged as *safety critical*. If any safety critical condition from any topic monitor is satisfied then the boolean message from the topic `/safe_operation` (see section 'Topics') will be set to False. By default, if sentor hears that all of the safety critical conditions that it listens to are unsatisfied for `safe_operation_timeout` seconds (this parameter can be found in `sentor/launch/sentor.launch`) then safe operation will be set to True. 

If the parameter `auto_safety_tagging` (see `sentor/launch/sentor.launch`)  is set to False then sentor will *not* set safe operation to True automatically. Instead the service `/sentor/set_safety_tag` (see section 'Services') must be called.


## Autonomy Critical Conditions

Working much like safety critical conditions, if any autonomy critical condition from any topic monitor is satisfied then the boolean message from the topic  `/pause_autonomous_operation`  will be True and the topic `/sentor/event` will report that safe autonomous operation is False (i.e. the latter is the invert of the former). If the parameter `independent_tags` (see `sentor/launch/sentor.launch`) is False (default) then sentor must hear that both autonomy critical conditions *and* safety critical conditions are unsatisfied for  `safe_operation_timeout`  seconds before safe autonomous operation is True. In this case it is possible to have safe operation without safe autonomous operation, but it is not possible to have safe autonomous operation without safe operation. If `independent_tags` is True then autonomy critical tags and safety critical tags behave independently.

If the parameter `auto_safety_tagging` is set to False then sentor will *not* set safe autonomous operation to True automatically. Instead the service `/sentor/set_autonomy_tag` (see section 'Services') must be called.

## Topics

 - **name**: `/sentor/event`
 - **message type**: `std_msgs.msg.String`
 - **description**: All notifications are broadcast onto this topic, including the default notifications given when a condition is satisfied, notifications from processes and notifications specifying whether safe operation/safe autonomous operation is True or False. 
```
```
- **name**: `/sentor/rich_event`
- **message type**: `sentor.msg.SentorEvent`
 - **description**:  Broadcasts the `/sentor/event` message with some additional information, including the level of the message (INFO=1, WARN=2, ERROR=4) and a list of the nodes publishing to the topic being monitored.
```
```
 - **name**: `/sentor/monitors`
 - **message type**: `sentor.msg.MonitorArray`
 - **description**: Lists the conditions. For each, shows whether it is currently satisfied or unsatisfied, the name of the topic being monitored, the condition on the topic being evaluated, whether the condition is safety critical/autonomy critical or not and the tags for the condition specified in the config .
```
```
 - **name**: `/safe_operation`
 - **message type**: `std_msgs.msg.Bool`
 - **description**: Boolean specifying whether safe operation is True or False, publishing continuously at a default rate of 10 Hz (see parameter `safety_pub_rate` in `sentor/launch/sentor.launch`). This message can be considered as the **heartbeat** of the system being monitored. 
```
```
 - **name**: `/pause_autonomous_operation`
 - **message type**: `std_msgs.msg.Bool`
 - **description**: Boolean specifying whether pause autonomous operation is True or False, publishing continuously at a default rate of 10 Hz (`safety_pub_rate`). This message can be considered as the **heartbeat** of the system being monitored. 
 
 
## Services

 - **name**: `/sentor/stop_monitor`
 - **service type**: `std_srvs.srv.Empty`
 - **description**:  Stop monitoring topics.
```
```
 - **name**: `/sentor/start_monitor`
 - **service type**: `std_srvs.srv.Empty`
 - **description**:  Start monitoring topics.
```
```
  - **name**: `/sentor/set_safety_tag`
 - **service type**: `std_srvs.srv.SetBool`
 - **description**:  Set safe operation True/False on the `/safe_operation` topic.
```
```
  - **name**: `/sentor/set_autonomy_tag`
 - **service type**: `std_srvs.srv.SetBool`
 - **description**:  Set pause autonomous operation True/False on the `/pause_autonomous_operation` topic.

# Topic Mapping

Map statistics of arguments on topic messages according to the `map_frame` (default = 'map') to `base_frame` (default = 'base_link') tf transform. 

Below is an example topic map showing the average discrepancy (in meters) between the position of an autonomous mobile robot reported by GPS and the position of the robot reported by amcl (adaptive monte-carlo localisation) as it traverses an area approximately 20,000 meters squared.

![topic_map_example](images/gps_amcl_discrepancy.png)

## Launch

Example launch command:

```sh
roslaunch sentor topic_mapping.launch config_file:=$(rospack find sentor)/config/map.yaml
```
It is possible to pass a list of config files to the topic mapping node:
```sh
roslaunch sentor topic_mapping.launch config_file:=$(rospack find sentor)/config/map_1.yaml,$(rospack find sentor)/config/map_2.yaml
```
The topic mapping node will concatenate these into a single config.

## Config

The config file contains a list of dictionaries, where each dictionary sets a number of arguments to configure a topic map.

```yaml
- name: "/topic_name"
  arg: "msg.data"
  stat: "mean"
  limits: [11.0, 25.0, -40.0, -8.0]
  resolution: 1.5

- name: "/topic_name"
  arg: "not msg.data"
  stat: "stdev"
  map: "/home/user/maps/map.yaml"
  resolution: 1.5
```

- **name** (*str*): is the name of the topic to map.
- **arg** (*str*): the argument on the topic's message. The argument must evaluate to an instance of `float`, `int` or `bool`. If the argument evaluates to a boolean then it is converted to an integer (True=1, False=0). The python packages `math` and `numpy` can be used in the argument.
- **stat** (*str*): the statistic computed on the argument. Can be 'mean', 'sum', 'min', 'max' and 'stdev' (standard deviation). 
- **limits** (*list*): a list of four floats `[xmin, xmax, ymin, ymax]`, generally in units of meters, setting the limits of the topic map. 
- **map** (*str*): specify the topic map limits using a metric map config file instead of setting the limits manually in the above argument. The topic map limits will be equal to the metric map limits. See section 'Metric Map'. 
- **resolution** (*float*): the resolution of the topic map, generally in meters.
- **map_frame** (*str*): optional (default='map'), the coordinate frame of the topic map.
- **base_frame** (*str*): optional (default='base_link'), the coordinate frame of the robot.
- **rate** (*float*): optional, throttle the topic to have this rate. The topic mapping node performs mapping using a throttled version `/sentor/mapping/[thread_number]/[name]` of the topic. For use when mapping topics with rates that are too high for the topic mapping node to process properly.
- **N** (*int*): optional, process every *nth* message.
- **include** (*bool*): optional (default=True), map this topic (or not).

## Metric Map

The metric map config should be a yaml file and its corresponding image file (generally a png) should be located in the same directory. The config must contain the following fields: `image`, `resolution` and `origin`. An example is given below.

```yaml
image: map.png
resolution: 0.050000
origin: [-100.000000, -100.000000, 0.000000]
negate: 0
occupied_thresh: 0.65
free_thresh: 0.196

```

## Topics

 - **name**: `/sentor/topic_maps`
 - **message type**: `sentor.msg.TopicMapArray`
 - **description**: Publishes the list of topic maps, where each item in the list yields the topic map data and the topic map config. By default this topic is not published. To publish this topic see the argument `map_pub_rate` in `/sentor/launch/topic_mapping.launch`. The maximum rate is 1 Hz.

## Services

 - **name**: `/sentor/stop_mapping`
 - **service type**: `std_srvs.srv.Empty`
 - **description**:  Stop mapping topics.
```
```
  - **name**: `/sentor/start_mapping`
 - **service type**: `std_srvs.srv.Empty`
 - **description**:  Start mapping topics.
```
```
 - **name**: `/sentor/write_maps`
 - **service type**: `std_srvs.srv.Trigger`
 - **description**:  Saves each topic map as a numpy array to a pickle (pkl) file and its config to a yaml file. Stores these in a new directory named with a unique identifier, located in `$HOME/.sentor_maps`. The topic mapping node will create `$HOME/.sentor_maps` if it does not already exist.
```
```
 - **name**: `/sentor/get_maps`
 - **service type**: `sentor.srv.GetTopicMaps`
 - **description**:  Returns the list of topic maps, where each item in the list yields the topic map data and the topic map config. 
```
```
  - **name**: `/sentor/clear_maps`
 - **service type**: `std_srvs.srv.Empty`
 - **description**:  Clears all topic map data.



