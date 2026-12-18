^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
Changelog for package revo2_description
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

2.0.1 (2026-12-18)
------------------
* Resolve the single-hand ros2_control include through the published
  ``brainco_hand_driver`` package. Model-only visualization remains independent.
* Update the English and Chinese integration instructions. Joint geometry,
  limits and mimic parameters are unchanged from 2.0.0.

2.0.0 (2026-12-03)
------------------
* Update left/right hand joint origins, centers of mass and inertia tensors; regenerate standalone URDFs.
* Set thumb metacarpal limits to 0~1.57 rad and proximal/distal limits to 0~1.03 rad; set thumb distal mimic multiplier to 1.0.
* Set index, middle, ring and pinky distal limits to 0~1.63 rad and mimic multipliers to 1.155.
* Rename root links to ``left_hand_base_link`` / ``right_hand_base_link`` and update TF and RViz configurations.
* Add ``revo2_hand.xacro`` for left/right hand mounting with configurable parent link and mounting pose.
* Add ``revo2.single.system.xacro`` for single-hand ros2_control integration with ``revo2_driver``, plus initial-position and RViz configurations.
* Fix visualization launch files to instantiate the hand macros; add the ``tf2_ros`` runtime dependency.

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
