# openrosde_turtlebot3_behaviors

The `openrosde_turtlebot3_behaviors` directory contains the FlexBE behavior package for the Robotis TurtleBot3 platform on ROS 2.

- Maintainer: Lotfi El Hafi ([lotfi@coarobo.com](mailto:lotfi@coarobo.com)).
- Author: Lotfi El Hafi ([lotfi@coarobo.com](mailto:lotfi@coarobo.com)).

## Usage

Start the FlexBE behavior engine and WebUI:

```shell
ros2 launch openrosde_launch flexbe_webui_default.launch.xml
```

The behavior moves the robot with Nav2, so start the navigation and give the initial pose first.

## Behaviors

| Behavior | Description |
| --- | --- |
| `TurtleBot3 Example Behavior` | Example looping navigation between two waypoints |

## External Resources

- FlexBE Behavior Engine: [https://github.com/FlexBE/flexbe_behavior_engine](https://github.com/FlexBE/flexbe_behavior_engine)
- FlexBE WebUI: [https://github.com/FlexBE/flexbe_webui](https://github.com/FlexBE/flexbe_webui)
