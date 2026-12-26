# my_bot

A starting point for a **ROS 2 robot**: the package layout, a launch file, an empty robot model and an empty Gazebo world, ready to be filled in.

> [!NOTE]
> This is still the unchanged *Robot Package Template*. The robot has no body, wheels or sensors yet, so there is nothing to see or drive. Its progress is listed below.

## How it fits together

```mermaid
flowchart LR
  A[description/<br/>robot.urdf.xacro] --> B[launch/<br/>rsp.launch.py]
  B --> C[robot_state_publisher]
  C --> D[/robot_description/]
  C --> E[/tf · /tf_static/]
  D --> F[RViz or Gazebo]
  E --> F
```

`rsp.launch.py` reads the robot model and starts `robot_state_publisher`, which tells the rest of ROS what the robot looks like and where its parts are.

## Guide

You need Ubuntu with ROS 2 installed, plus two packages:

```bash
sudo apt install ros-$ROS_DISTRO-xacro ros-$ROS_DISTRO-robot-state-publisher
```

**Build it**

```bash
mkdir -p ~/ros2_ws/src && cd ~/ros2_ws/src
git clone https://github.com/seifheggy/my_bot.git
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
```

**Start it**

```bash
ros2 launch my_bot rsp.launch.py
```

Use `use_sim_time:=true` when running with a simulator.

**Check it** in a second terminal, after running `source ~/ros2_ws/install/setup.bash`:

```bash
ros2 topic echo /robot_description --once
```

**Rename it:** replace every `my_bot` in the files, and the folder name, with your robot's name.

## Progress report

Based on the files in this repository, last changed in December 2024.

| Part | State |
|---|---|
| Package layout and build file | Done (template) |
| Launch file for the robot model | Done (template) |
| Robot model | Only an empty `base_link` |
| Gazebo world | Sun and ground only |
| Sensors, wheels, control, navigation | Not started |

**Next steps**

- [ ] Fill in the description, maintainer and licence in `package.xml`
- [ ] Add `xacro` and `robot_state_publisher` as dependencies in `package.xml`
- [ ] Draw the chassis and wheels in `robot.urdf.xacro`, and add a picture here
- [ ] Add a launch file for Gazebo, then drive the robot

## Files

| Path | What it is |
|---|---|
| `description/robot.urdf.xacro` | The robot model |
| `launch/rsp.launch.py` | Starts `robot_state_publisher` |
| `worlds/empty.world` | Empty Gazebo world |
| `config/empty.yaml` | Placeholder for settings |
| `package.xml`, `CMakeLists.txt` | Package information and build rules |

## License

Apache License 2.0. See [LICENSE.md](LICENSE.md).
