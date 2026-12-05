# Running the inspection on the real UR3e

One terminal per step. Source ROS 2 and the workspace in each:

```bash
source /opt/ros/humble/setup.bash && source ~/shoe_inspection_ws/install/setup.bash
```

**1. Camera pose on the wrist** (result of the eye-in-hand calibration):

```bash
ros2 run tf2_ros static_transform_publisher \
  --x -0.050036 --y 0.042568 --z 0.021518 \
  --qx -0.003951 --qy -0.007457 --qz -0.692347 --qw 0.721515 \
  --frame-id tool0 --child-frame-id camera_color_optical_frame
```

**2. UR driver** (set `robot_ip` to your robot's address):

```bash
ros2 launch ur_robot_driver ur_control.launch.py ur_type:=ur3e robot_ip:=192.168.1.102 launch_rviz:=false
```

**3. MoveIt:**

```bash
ros2 launch ur_moveit_config ur_moveit.launch.py ur_type:=ur3e use_fake_hardware:=false launch_rviz:=true
```

**4. RealSense camera:**

```bash
ros2 launch realsense2_camera rs_launch.py align_depth.enable:=true
```

**5. Shoe localization:**

```bash
python3 ~/shoe_inspection_ws/scripts/localization_node.py
```

**6. Camera view (optional):**

```bash
ros2 run rqt_image_view rqt_image_view
```

**7. Inspection node:**

```bash
python3 ~/shoe_inspection_ws/scripts/shoe_inspection_node.py
```

**8. Start the photo sequence:**

```bash
ros2 topic pub --once /start_photo_sequence std_msgs/msg/Bool "data: true"
```
