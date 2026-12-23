# ROS 2 robot arm with IK control

Simplified Gen3-inspired 7DOF arm model (not the official Kinova model,
kinematics only: no physics, no gripper, no physical arm). A trajectory
publisher sends Cartesian targets at 20 Hz; a damped-least-squares IK
controller publishes `/joint_states` and `/arm/ee_pose`.

Measured: 447 targets, max IK solver residual 0.100 mm (position IK only).

Video: https://cnpcshangbo.github.io/assets/research/ros2-practice/kinova_arm_demo.mp4

## Run

In a ROS 2 Jazzy environment (e.g. `ros:jazzy-ros-base` Docker), put
`ros2_ws/src` on the workspace path / PYTHONPATH as the scripts in
`scripts/` do, then run the trajectory publisher and arm controller
nodes. `tools/` renders the video from the controller log.

## Honest label

ROS 2 practice project built in December 2026 (started 2026-12-22) in
Docker with simulated/synthetic input. No physical robot or real sensor
was used, and this is not prior work experience. Built with AI
coding-agent assistance; reviewed by Bo Shang.

Write-up (all five systems): https://cnpcshangbo.github.io/posts/2026/12/ros2-practice-five-systems/
Index of the five repos: https://github.com/cnpcshangbo/ros2-practice
