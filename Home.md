# Lab Course Setup

This repository is for developing agents using the ros2 clips executive for the robocup logistics league.

The ros2-clips-executive can be found here: https://github.com/fawkesrobotics/ros2-clips-executive/tree/tviehmann/major-cleanup

## General setup for goal-reasoning with the ros2-clips-executive:

## Preface for ROS2

We will use [ros2 jazzy](https://docs.ros.org/en/jazzy/index.html).

Key aspects when working with ROS 2:
 - projects utilize different packages
 - packages are organized in [workspaces](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Creating-A-Workspace/Creating-A-Workspace.html)
 - [colcon](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Colcon-Tutorial.html) is used to build packages in a workspace
 - [vcstool](https://github.com/dirk-thomas/vcstool) and repos files may be used to fetch packages from multiple sources to easily set up workspaces
 - ROS is tightly scoped, workspaces need to be sourced for them to be available in your current environment (here, environment typically refers to your current terminal)

### Getting familiar with ROS 2 base installation

ROS 2 offers several [meta packages](https://ros.org/reps/rep-2001.html) that can provide you with the core features needed in every ROS environment.

On Ubuntu machines the base installation is located under `/opt/ros/jazzy`, **on our Fedora-based lab machines the base installation is located at** `/usr/lib64/ros2-jazzy` as this matches packaging guidelines for fedora. The ROS packages on fedora come from [here](https://copr.fedorainfracloud.org/coprs/tavie/ros2/).

To source your base installation, simply run:
```
source /usr/lib64/ros2-jazzy/setup.bash
```
This will give you access in your current terminal to basic ros2 features, such as the ros2 command line interface [ros2cli](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools.html).

```bash
ros2 --help           # check out what the cli offers
ros2 pkg list         # example to list all packages known in your environment
ament_index packages  # another useful tool to query the ament_index directly, which is enabling all this scoping magic
```

**Task 1:** Get familiar with the basics of ROS 2 by doing the [basic CLI tutorials](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools.html)

Notes:
1) You do not have to (and in fact, can not install anything on the system, meaning that you should ignore all commands asking you to install packages via `apt` as those packages should already be available for you and are installed via `dnf` by the system administrator.
2) Remember, sourcing the base installation is different compared to the description in the tutorials, as described above!


## Setup ros2-clips-executive
Now that you are familiar with the basics of ROS, ime to setup our infrastructure with CLIPS:

We will setup the our project using 3 different workspaces as follows follows:
```bash
ros2/
 deps_clips_executive_ws # for dependencies that we do not need to update
 clips_executive_ws
 labcegor_ws
```
The idea is to have one workspace for dependencies that are not relevant.

Firstly, create a directory structure for ros2 workspaces

```bash
mkdir -p ~/ros2/{clips_executive_ws,deps_clips_executive_ws/labcegor_ws}/src
```

Then, get the [ros2-clips-executive](https://github.com/fawkesrobotics/ros2-clips-executive/tree/tviehmann/major-cleanup) by following the build steps.

Note: Make sure to always be on the correct branch, which for now is `tviehmann/major-cleanup`.

**Task 2:** Get Familiar with the CLIPS-Executive by reading through the following readmes:
1. [Main repository](https://github.com/fawkesrobotics/ros2-clips-executive/blob/tviehmann/major-cleanup/README.md)
2. [CLIPS Environment Manager](https://github.com/fawkesrobotics/ros2-clips-executive/blob/tviehmann/major-cleanup/cx_clips_env_manager/README.md)
3. [File Load Plugin](https://github.com/fawkesrobotics/ros2-clips-executive/blob/tviehmann/major-cleanup/cx_plugin/README.md)
4. [Executive Plugin](https://github.com/fawkesrobotics/ros2-clips-executive/tree/tviehmann/major-cleanup/cx_plugins/executive_plugin/README.md)
5. [Ros Msgs Plugin](https://github.com/fawkesrobotics/ros2-clips-executive/tree/tviehmann/major-cleanup/cx_plugins/ros_msgs_plugin/README.md)
3. [cx_bringup](https://github.com/fawkesrobotics/ros2-clips-executive/blob/tviehmann/major-cleanup/cx_bringup/README.md)

**Task 3:** Utilizing the FileLoad plugin and the Executive plugin, try to control the Turtlebot by publishing to the topics `/turtle1/cmd_vel` and subscribing to the topic `/turtle1/pose`. Try to steer the turtle to a position of your choice (within some tolerances) using these topics.

You can use this repository to start the task and you should perform a few basic steps that will help you on your mission:
1. Create a new workspace (e.g., `~/ros2/labcegor_ws`)
2. inside the `src` directory of the workspace, create a new package, e.g., via:
```
 ros2 pkg create --build-type ament_cmake --license Apache-2.0 labcegor_bringup
```
3. Inside the package, you need `param` and `launch` and `clips` directories directories that also need to be installed in the respective CMakeLists.txt via 
```cmake
install(DIRECTORY launch params DESTINATION share/${PROJECT_NAME})
install(DIRECTORY clips/ DESTINATION share/${PROJECT_NAME}/clips/${PROJECT_NAME}/)
``` 
4. A simple launch file adapted from cx_bringup will probably suffice for you:
```python
import os

from ament_index_python.packages import get_package_share_directory

from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument, SetEnvironmentVariable
from launch.actions import OpaqueFunction
from launch.substitutions import LaunchConfiguration
from launch_ros.actions import Node


def launch_with_context(context, *args, **kwargs):
    expertino_dir = get_package_share_directory('expertino')
    manager_config = LaunchConfiguration("manager_config")
    log_level = LaunchConfiguration('log_level')
    manager_config_file = os.path.join(expertino_dir, "params", manager_config.perform(context))
    declare_model_file_cmd = DeclareLaunchArgument(
        'model_file',
        default_value=os.path.join(expertino_dir + "/clips/domain.pddl"),
        description='PDDL Model file')


    cx_node = Node(
        package='cx_bringup',
        executable='cx_node',
        output='screen',
        emulate_tty=True,
        parameters=[
            manager_config_file,
        ],
        arguments=['--ros-args', '--log-level', log_level]
    )
    return [cx_node]

def generate_launch_description():
    declare_log_level_ = DeclareLaunchArgument(
        "log_level",
        default_value='info',
        description="Logging level for cx_node executable",
    )
    declare_manager_config = DeclareLaunchArgument(
        "manager_config",
        default_value="clips_env_manager.yaml",
        description="Name of the CLIPS environment manager configuration",
    )

    refbox_node = Node(
            package='expertino',
            executable='refbox.py',
            name='refbox_node',
            output='screen',  # Show the output in the terminal
            emulate_tty=True,  # Emulate a terminal to support interactive commands
            parameters=[
                {'terminal': 'gnome-terminal'},
                {'shell': 'bash'}
            ],
        )

    # The lauchdescription to populate with defined CMDS
    ld = LaunchDescription()

    ld.add_action(declare_log_level_)
    ld.add_action(declare_manager_config)
    # ld.add_action(plansys2_node_cmd)

    ld.add_action(OpaqueFunction(function=launch_with_context))
    #ld.add_action(refbox_node)

    return ld
```


## Cyclone DDS Config
In order to not multicast to other lab machines, we will need to setup [Cyclone-DDS](https://cyclonedds.io/docs/cyclonedds/latest/config/index.html).
Open a new file in the editor of your choice:
```bash
gedit ~/cyclone_dds.xml
```
Paste this in:
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<?xml-model href="https://raw.githubusercontent.com/eclipse-cyclonedds/cyclonedds/master/etc/cyclonedds.xsd" schematypens="http://www.w3.org/2001/XMLSchema" ?>
<CycloneDDS xmlns="https://cdds.io/config">
<Domain Id= "any">
	<General>
		<Interfaces>
			<NetworkInterface address="127.0.0.1"/> 
		</Interfaces>
	<AllowMulticast>true</AllowMulticast>
	<EnableMulticastLoopback>true</EnableMulticastLoopback>
	</General>
</Domain> 
</CycloneDDS>

```
Lastly, register Cyclone-DDS as your ROS middleware (replace `<YOUR-USER-NAME>` by your user name) by putting these lines in your terminal config (`.bashrc`):
```bash
gedit ~/.config.xml
```
```bash
  export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
  export CYCLONEDDS_URI=file:///home/<YOUR-USER-NAME>/cyclone_dds.xml
```
Notes:
1) This In order for these changes to take effect in existing terminals (and terminal tabs), they need to reload the `.bashrc` again:

```bash
source ~/.bashrc
```
2) It might require to stop the ros2 daemon once for the changes to take effect:

```bash
ros2 daemon stop
```
