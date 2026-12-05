# Vision-Guided Shoe Inspection with a UR3e

A UR3e with an Intel RealSense D435 on its wrist finds a shoe, moves the camera to viewpoints around it without collisions, and photographs it for defect detection. The pipeline was built first in Gazebo, then moved to the real robot. ROS 2 Humble, MoveIt 2, Gazebo (Ignition), PyTorch.

Group project of 8 students at Clermont-Auvergne INP (SIGMA), part of the REMAIN (Interreg SUDOE) project, 2025–2026:
- Chahd Souleimani Houti Hassani
- Lila Moustapha Soule
- Thomas Noirot
- Kamil Benmadi
- Kevin Palaio Correia
- Mohamed Taher Guerbej
- Hazem Nefzi
- Mohamed Ali Jomaa Ghouil

The full report (April 2026) is in [`docs/Shoe_Inspection_Report.pdf`](docs/Shoe_Inspection_Report.pdf).

## Pipeline

1. **Hand-eye calibration** (eye-in-hand) with an ArUco marker and the Tsai-Lenz method (`easy_handeye2`).
2. **Shoe localization** from the depth image: table-plane estimate, object mask, contour filtering, then projection to a 3-D position and yaw (`scripts/localization_node.py`).
3. **Inspection viewpoints** (`scripts/shoe_inspection_node.py`):
   - Five viewpoints on an elliptical dome around the shoe, defined in the shoe's own frame.
   - At each viewpoint, the camera orientation is computed so the camera looks straight at the shoe, correcting for its mounting offset on the wrist.
   - Table, shoe and camera body are registered as MoveIt collision objects. Planning uses RRT* at reduced speed.
4. **Defect detection** (`src/defect_detection`): a U-Net segments damage, then a CNN labels each region as a hole or a scratch.

**Results (from the report):**
- 4 of 5 viewpoints were photographed on the real robot. In simulation it was 3 of 5, limited by the arm's reach.
- Detection works well on smartphone photos. It drops on images from the robot camera (different viewpoint and lighting), so the next step is training on robot-camera images.

## Repository layout

```
src/
  defect_detection/   ROS 2 package: U-Net + CNN detection node (node_dd) and photo node,
                      trained weights in modeles/
  ur3e_sim_launch/    simulation launch: UR3e, controllers, inspection world, RViz config
  shoe_env/           Gazebo world and the scanned shoe model
  ur3e_env/           lab world (table, shoe, UR3e) used for early tests
scripts/
  shoe_inspection_node.py   viewpoint planning and photo sequence (MoveIt 2)
  localization_node.py      shoe localization from the RealSense depth image
docs/
  Shoe_Inspection_Report.pdf
  simulation_commands.md    commands used to run the simulation
  real_robot_commands.md    commands used on the real UR3e
```

## Running it

Clone into `~/shoe_inspection_ws`; the nodes save and read images under that folder.

```bash
git clone <this repository> ~/shoe_inspection_ws
cd ~/shoe_inspection_ws
colcon build --symlink-install
source install/setup.bash
```

You also need:
- the Universal Robots ROS 2 driver, description and MoveIt configuration (`ros-humble-ur`)
- `realsense2_camera` for the real robot
- `easy_handeye2` for calibration
- PyTorch for the detection node

**Simulation:** see [`docs/simulation_commands.md`](docs/simulation_commands.md). It starts with:

```bash
ros2 launch ur3e_sim_launch spawn_inspection_world.py
```

**Real robot:** see [`docs/real_robot_commands.md`](docs/real_robot_commands.md). In short:
1. Start the UR driver, MoveIt and the RealSense.
2. Run the localization and inspection nodes.
3. Trigger the photo sequence:

```bash
ros2 topic pub --once /start_photo_sequence std_msgs/msg/Bool "data: true"
```

## Credits

The shoe model in `src/shoe_env/models/` is "Men's ASV Billfish Boat Shoe in Dark Brown Leather" from Google Scanned Objects, © 2020 Google LLC, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
