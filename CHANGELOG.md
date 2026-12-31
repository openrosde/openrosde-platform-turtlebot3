# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/2.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [4.0.0-beta.1] - 2026-12-31

Version 4 of the TurtleBot3 follows the new names of OpenRoSDE, and corrects its example behaviors.
It goes with the core 4.0 of OpenRoSDE.
It is a beta, since this version has never run on a real TurtleBot3, so keep a person beside the robot, with its emergency stop at hand, for its first motions.
On ROS 2 it is experimental, and has run in simulation only.

### Added

- On ROS 2, an example behavior of FlexBE loops between two waypoints (#4).
- On ROS 2, the simulation runs without a screen, such as over SSH (#4).

### Changed

- **Breaking:** The platform on ROS 1 is now `turtlebot3-ros1`, and its workspace moves from `ros/` to `ros1/` (#4).
  Migration: update the core and this repository together, then run `bash ./SWITCH-ROBOT-PLATFORM.bash turtlebot3-ros1`, while the core still accepts the old name `turtlebot3` with a warning.
- Every command that moves the real robot has a warning beside it, and `README.md` says what has run on real hardware so far (#4).

### Removed

- **Breaking:** The Terminator layouts are gone, since `RUN-TMUX-SESSION.bash` opens the same terminals (#4).

### Fixed

- On ROS 2, the robot turns to its final heading in Nav2, where it could wait close to its target until the goal failed (#4).
- On ROS 1, the example behavior drives to waypoints inside the map (#4).

## [3.1.0] - 2026-12-31

The first version of the TurtleBot3 in its own repository.
It goes with the core 3.1 of OpenRoSDE.

### Added

- The platforms `turtlebot3` on ROS 1 Noetic and `turtlebot3-ros2` on ROS 2 Lyrical run the Robotis TurtleBot3 (Waffle Pi), with navigation and Gazebo.

[Unreleased]: https://github.com/openrosde/openrosde-platform-turtlebot3/compare/v4.0.0-beta.1...dev
[4.0.0-beta.1]: https://github.com/openrosde/openrosde-platform-turtlebot3/compare/v3.1.0...v4.0.0-beta.1
[3.1.0]: https://github.com/openrosde/openrosde-platform-turtlebot3/releases/tag/v3.1.0
