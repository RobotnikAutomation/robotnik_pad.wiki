# robotnik_pad
This package is intended to be used as a standard pad for all Robotnik robots. 

## Dependencies 
The package depends on some Robotnik packages:

- rcomponent [🔗](https://github.com/RobotnikAutomation/rcomponent/)
```bash
git clone https://github.com/RobotnikAutomation/rcomponent
```
- robotnik_msgs [🔗](https://github.com/RobotnikAutomation/robotnik_msgs/)
```bash
git clone https://github.com/RobotnikAutomation/robotnik_msgs
```

This package may depend on other Robotnik or ROS standard packages in function of the handlers that are developed. The standard ROS packages can be installed using the rosdep install command:

```bash
# in the workspace folder
rosdep install --from-path src --ignore-src -y -r
```
---

### How To Launch it
```bash
roslaunch robotnik_pad robotnik_pad.launch
```

This will launch two nodes: 
- **joy**: This node is in charge of reading from the joystick and publish the information (sensor_msgs/Joy) through a topic
- **robotnik_pad_node**: This node will load the different plugins included in the config file