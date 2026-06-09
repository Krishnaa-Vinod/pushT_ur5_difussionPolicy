# PushT UR5 Diffusion Policy

This project implements a Diffusion Policy for a UR5 robot performing a PushT task in an Isaac Sim environment via ROS 2.

## Environment Setup

### Conda Environment
Use the following conda environment:
```bash
conda activate env_isaacsim
```

### ROS 2 Setup
Ensure your ROS 2 (Humble) workspace is built:
```bash
cd /mnt/NewVolume1/ur5_tbar_simulation
colcon build --symlink-install
source install/setup.bash
```

## Workflow

### 1. Data Collection
Run the simulation and the data collection script:
```bash
# In one terminal, run the Isaac Sim environment with the UR5 robot
# In another terminal:
python3 src/data_collection/scripts/data_collection.py
```

### 2. Prepare Dataset for LeRobot
Convert the collected data into the LeRobot format:
```bash
python3 scripts/create_episodes_jsonl.py
python3 scripts/create_episodes_stats_jsonl.py
```

### 3. Training
Train the Diffusion Policy:
```bash
python3 scripts/3_train_policy_mod.py
```

### 4. Evaluation
Evaluate the trained policy in the ROS 2 environment:
```bash
python3 scripts/2_evaluate_pretrained_policy_ROS.py
```

## Visuals
![Simulation Screenshot](Screenshot%20from%202026-06-09%2015-43-32.png)
![Evaluation Screenshot](Screenshot%20from%202026-06-09%2015-43-40.png)

### Video Demonstration
[Watch the recording](Screenrecord%20from%202026-06-09%2015-43-32.mp4)

---
*Developed as part of the UR5 T-Bar Simulation project.*
