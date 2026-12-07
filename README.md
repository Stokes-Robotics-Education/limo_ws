# LIMO Curriculum Workspace (ROS 1)

Companion C++ and Python code for the Stokes Robotics LIMO curriculum. This
repository contains lesson templates, project templates, and helpers for moving
the LIMO robot and reading its lidar and camera.

This is the original **ROS 1 / catkin** workspace. The curriculum and code are
being migrated to **ROS 2 Foxy in a separate repository**. The code here uses
`roscpp` and `rospy`; it has not been converted to ROS 2.

## Packages

| Package | Contents |
| --- | --- |
| `lesson_package` | C++ lesson templates for programming basics and inputs/outputs, plus motion and sensor helpers. |
| `python_lesson_package` | Python lesson templates and `stokes_limo_functions.py`. |
| `project_package` | C++ project templates (`program_1` through `program_5`), `square_demo`, and motion and sensor helpers. |
| `python_project_package` | Python project templates (`program_1.py` through `program_5.py`), `square_demo.py`, and `stokes_limo_functions.py`. |

Lesson filenames correspond to curriculum lesson numbers, such as `3-1`
(creating and executing programs), `4-3` (lidar), and `4-5` (camera). Many files
are intentionally student-editable templates with a marked area for lesson code,
rather than completed solutions. Use them alongside the corresponding lesson
plans, worksheets, challenges, and example-code documents, which are maintained
outside this repository.

## Requirements

- A ROS 1 environment with catkin, `roscpp`, `rospy`, standard message packages
  (`std_msgs`, `geometry_msgs`, `sensor_msgs`), `image_transport`, and `cv_bridge`.
- Python 3 with compatible `rospy` bindings and the LIMO `pylimo` SDK for the
  Python examples. The SDK is not included here.
- A configured LIMO robot and the appropriate base, lidar, and camera drivers
  for examples using those devices. Driver launch files are not included here.

The repository does not pin a tested ROS 1 distribution or provide a complete
environment installer. Use the ROS 1 environment supplied for your robot and
curriculum, and verify its Python and driver compatibility.

## Build

In a shell configured for ROS 1, source your installed distribution and build
from the workspace root. Replace `<ros1-distro>` with your installation name:

```bash
source /opt/ros/<ros1-distro>/setup.bash
cd /path/to/limo_ws
catkin_make
source devel/setup.bash
```

The repository includes historical `build/` and `devel/` output. These files
can contain paths and settings from the original machine; they are not portable
build results. Use a fresh workspace containing the `src/` directory if those
cached outputs interfere with building. Source the resulting workspace in each
terminal used to run examples.

## Run examples

Start a ROS master with `roscore` if one is not already running, and start the
robot's required drivers using its setup instructions. In another terminal,
source the ROS 1 installation and workspace, then run the chosen lesson:

```bash
# C++ lesson template
rosrun lesson_package 3-1

# Python lesson template
rosrun python_lesson_package 3-1.py
```

Project templates use the same pattern:

```bash
rosrun project_package program_1
rosrun python_project_package program_1.py
```

Fill in the template as directed by the lesson before expecting activity.
Rebuild after changing C++ code. Python lesson scripts import the sibling
`stokes_limo_functions.py`; ensure that module remains importable in your
runtime environment.

## Robot interfaces

The C++ motion helpers publish `geometry_msgs/Twist` on `cmd_vel`. The Python
motion helpers call `pylimo` directly. Both language tracks provide `Drive`,
`Turn`, and `Strafe` helpers; strafing requires a compatible robot drive mode.

Sensor helpers read `/scan` (`sensor_msgs/LaserScan`) and
`/camera/color/image_raw` (`sensor_msgs/Image`). Their scan indices and image
byte offsets assume the original sensor configuration. Check those assumptions
before using a different lidar, camera resolution, or image encoding.

## Original workspace limitations

- Package manifests contain placeholder metadata and incomplete dependency
  declarations, including a `string` dependency in `project_package` that
  should not be assumed to resolve as a ROS package.
- Python lesson helper installation is not explicitly configured in that
  package's CMake file; module discovery may require environment setup.
- Motion helpers do not consistently send an explicit stop command when they
  finish. Review the program and robot stop behavior before running motion
  examples, with clear space and the robot's stop control available.
- The build and run instructions above describe the existing source layout;
  they have not been validated on a ROS 1 robot as part of adding this README.

These details document the original workspace for reference during the ROS 2
migration. Preserve lesson numbering and keep curriculum instructions aligned
with their corresponding code when porting examples.
