^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Changelog for package revo2_description
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

2.0.0 (2026-12-03)
-----------
* Sync model resources with the integrated ``brainco_hand_ros2/revo2_description`` package; retain package version 1.1.1 and previous release history.
* Rename hand root links to ``left_hand_base_link`` / ``right_hand_base_link`` and update visualization transforms and RViz frames.
* Update both hands' centers of mass and inertia tensors to the integrated model; mesh resources are unchanged.
* Replace the previous thumb origin compensation with the integrated origins. Set thumb metacarpal limit to 1.57 rad and proximal/distal limits to 1.03 rad; set thumb distal mimic multiplier to 1.0.
* Set the four fingers' distal limits to 1.63 rad and their mimic multipliers to 1.155, replacing the previous per-finger ratios.
* Add ``revo2_hand.xacro`` for attaching either hand to a parent link with configurable mounting offsets.
* Add ``revo2.single.system.xacro`` for standalone ros2_control integration with ``revo2_driver``, including mock hardware and tactile polling arguments. This entry point requires the driver package; model-only visualization does not.
* Add and install initial joint-position configuration and the single-hand RViz configuration.
* Expand and instantiate hand macros in visualization launch files; declare the existing static-transform publisher dependency on ``tf2_ros``.
* Regenerate standalone left/right URDF files from the synchronized macros to preserve existing URDF consumers.

1.1.1 (2026-08-20)
------------------
* Align thumb abduction limit to 0~89 deg and MCP limit to 0~60 deg with current mass-production version (20260818)
* Sync ``.urdf`` and ``.urdf.xacro``

1.1.0 (2026-08-16)
------------------
* Thumb abduction: redefine zero by +3 deg metacarpal joint origin offset; limits 0~90 deg
* Thumb MCP/PIP: motion limits 0~62 deg / 0~66 deg; PIP mimic 1.0945x
* Four-finger PIP: motion limits 0~97 deg; mimic 1.131 / 1.267 / 1.252 / 1.271
* Keep thumb MCP/PIP origin compensation (+9 deg / +6 deg); mass/inertia unchanged
* Sync ``.urdf`` and ``.urdf.xacro`` for all joint changes

1.0.0 (2025-10-20)
------------------
* Initial release of Revo2 description package (ROS2)
* Added URDF models for left and right Revo2 hands
* Added RViz and Gazebo launch files for visualization and simulation
* Added Docker support for easy deployment
