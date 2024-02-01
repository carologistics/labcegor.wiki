# Lab Course Setup

This repository is for developing agents using the ros2 clips executive for the robocup logistics league.

The ros2-clips-executive can be found here: https://github.com/fawkesrobotics/ros2-clips-executive

## General setup for goal-reasoning with the ros2-clips-executive and fawkes:

We have an [ansible](https://www.ansible.com/overview/how-ansible-works) repository within the [carologistics](https://github.com/carologistics) organization (it is private, you will need to be part of the organization to see it).

In order to do the basic setup, follow these steps:
https://github.com/carologistics/fawkes-robotino/wiki/How-to-setup-on-Fedora

It will provide you with:
 - the tools from the [robocup-logistics organization](https://github.com/robocup-logistics) you need in order to play RCLL games, namely the rcll-refbox and rcll-refbox-frontend projects
 - basic ros2 setup on fedora [using these packages](https://copr.fedorainfracloud.org/coprs/tavie/ros2/)
 - basic fawkes setup with RCLL flavor

## Preface for ROS2

We will use [ros2-humble](https://docs.ros.org/en/humble/Releases/Release-Humble-Hawksbill.html#).

Key aspects when working with ROS 2:
 - projects contain different packages
 - packages are organized in workspaces
 - [colcon](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Colcon-Tutorial.html) is used to build packages in a workspace
 - [vcstool](https://github.com/dirk-thomas/vcstool) and repos files may be used to fetch packages from multiple sources

## Setup ros2-clips-executive

Firstly, create a directory structure for ros2 workspaces

```bash
mkdir -p ~/ros2/{cx_ws,labcegor_ws}/src
```

Then, get the [ros2-clips-executive](https://github.com/fawkesrobotics/ros2-clips-executive):

```bash
git clone -b dswoboda/simple-agent https://github.com/fawkesrobotics/ros2-clips-executive.git ~/ros2/cx_ws/src/ros2-clips-executive
cd ~/ros2/cx_ws/src/ros2-clips-executive
vcs import < dependency.repos
cd ~/ros2/cx_ws/
colcon build --symlink-install
```

source the workspace

```bash
source ~/ros2/cx_ws/install/setup.bash
```

## Setup labcegor repository

Clone this repo in the `labcegor_ws` workspace created before and build it as usual.
Note that the `cx_ws` needs to be sourced in order to build it.
```bash
git clone https://github.com/carologistics/labcegor.git ~/ros2/labcegor_ws/src/labcegor
cd ~/ros2/labcegor_ws/
colcon build --symlink-install
```

Also, source this workspace, it contains the labcegor package:
```bash
source ~/ros2/labcegor_ws/install/setup.bash
```

You can run the agent through:
```bash
cd ~/ros2/labcegor_ws/
ros2 launch labcegor agent.launch.py
```

ROS per default saves log files to ~/.ros/log

## Git Rules

Labcegor is the base repository for the Lab. Please create a new branch for each year of the Lab session eg. for 2023 it is Labcegor_2023WS.

Similarly, each student working on that year's Labcegor branch should create individual work branches using their initials from that branch eg. adas/labcegor.

EXAMPLE:

I want to create a "feature branch" from the Labcegor_2023WS branch.

Currently on the branch Labcegor_2023WS, I do:

```bash
git checkout -b adas/myfeature Labcegor_2023WS
```
... (some work)

```bash
git commit -am "Domain: my first feature"
git push origin adas/myfeature
```
Please use meaningful comments for each commit

Please use the reviewer system for every pull request that is made. 

## 23.11.2023

change the branch in the ros2-clips-executive to `tviehmann/lookup-executor-by-node-id`

update the labcegor branch to the latest changes

build both projects again

open the clips_executive.yaml file in the labcegor package (params directory) and search for the value of clips-dir.
It contains a path that you need to adjust to your setup.


For Protobuf communication, the code that interfaces between clips and protobuf is here:

https://github.com/fawkesrobotics/clips-protobuf/tree/dswoboda/ros2-cx-adaptions/src

The old agent is a good starting point to check out how to interact with the refbox, in refbox-worldmodel.clp we have the receiver side, which takes information from the refbox:

https://github.com/carologistics/fawkes-robotino/blob/master/src/clips-specs/rcll-central/refbox-worldmodel.clp

In refbox-actions.clp we have code that sends messages to the refbox:

https://github.com/carologistics/fawkes-robotino/blob/master/src/clips-specs/rcll-central/refbox-actions.clp

If you want to receive protobuf messages, you will need to launch the refbox:

One terminal needs to run the refbox:
```bash
cd ~/rcll-refbox/bin
./llsf-refbox --cfg-mps mps/mockup_mps.yaml

```
And another terminal is for the frontend:
 ```bash
cd ~/rcll-refbox-frontend/
npm run serve
```
Once these are running, go to the frontend website, set a team, go to the setup phase, and then switch to production phase.


## 30.11.2023

change the branch in the ros2-clips-executive to `tviehmann/dummy_skiller`

update the labcegor branch to the latest changes

build both projects again

There is an updated wiki page in the ros2-clips-executive repository, it might be useful:
https://github.com/fawkesrobotics/ros2-clips-executive/wiki/Setting-up-a-new-Agent

The list of clips files to load from are located here:
https://github.com/fawkesrobotics/ros2-clips-executive/tree/master/cx_clips_executive/clips/core

## Cyclone DDS Config 02.01.2024
Please check out the branch `tviehmann/mongodb-storage-cleanup` in the refbox and then build it again (`make -j` in main directory).
Also, make sure your `refbox-frontend` is on the dev branch and the latest changes are pulled. To build the frontend, run `npm run build` or `yarn run build`, depending on which bundler you use.

## Cyclone DDS Config
In order to not multicast to other lab machines, we will need the following cyclonedds config:

```<?xml version="1.0" encoding="UTF-8" ?>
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
to enable cyclonedds, put this in your .carologistics_bashrc:
```
  export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
  export CYCLONEDDS_URI=file:///home/<YOUR-USER-NAME>/cyclone_dds.xml
```