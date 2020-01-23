# How To Launch it
```bash
roslaunch robotnik_pad robotnik_pad.launch
```

This will launch two nodes: 
- **joy**: This node is in charge of reading from the joystick and publish the information (sensor_msgs/Joy) through a topic
- **robotnik_pad_node**: This node will load the different plugins included in the config file