# Lerobot Parallel Gripper
This guide covers a linkage-based parallel gripper designed for the LeRobot SO-101 arms, intended as a fix for the broken or misaligned teeth commonly seen with printed rack-and-pinion parallel grippers.

The repository contains:
CAD and STL files
Build instructions (see below)

<div align="center">
  <img height="450px" alt="Screenshot 2026-05-24 155518" src="https://github.com/user-attachments/assets/a4ac51f4-5e63-4b8f-9350-29a00eb57094" />
  &nbsp;&nbsp;&nbsp;
  <img height="450px" alt="Screenshot 2026-05-24 215613" src="https://github.com/user-attachments/assets/37e36ed2-608a-4ee2-81a6-71ebc8764cff" />
</div>


## Bill of Materials
### Parts to Print
| Name | Material | Qty |
|------|----------|-----|
|motor_frame.stl|PLA|1|
|motor_frame_lid.stl|PLA|1|
|camera_mount.stl|PLA|1|
|camera_back_lid.stl|PLA|1|
|drive_arm.stl|PLA|1|
|link.stl|PLA|2|
|gripper_rail.stl|PLA|1|
|finger_base.stl|PLA|2|
|finger.stl|PLA|2|
|fingerpad.stl|TPU|2|

### Additional Hardware
| Name | Qty |
|------|-----|
|STS3215-12V (1 / 147) motor|1|
|U20CAM-1080p-1|1|
|M2x6mm tapping screw|4     |
|M2.5x10mm bolt|4|
|M2.5x6mm flat head bolt|2|
|M2.5 nut|8|
|M3x6mm pan head bolt|10    |
|M3 nut      |6     |
|M3x8mm bolt      |2     |
|M3x8mm flat head bolt      |4     |
|M3x12mm bolt      |8|
|M3x16mm bolt      |2     |
|Grease (optional)|1|

NOTE: 
- The M2x6mm tapping screws and M3x6mm pan head bolts come with the motors of the Lerobot. 
- The Grease reduce friction and ware between the gripper_rail and finger_base.

## Assembly Instructions
### Gripper Top Half Assembly
| M2x6mm Tapping Screws | M3x6mm Pan Head Bolts | M3x16mm Bolts | M3 Nuts | M3x8 Flat Head Bolts |
|:---------------------:|:---------------------:|:-------------:|:-------:|:--------------------:|
| 4 | 5 | 2 | 2 | 4 |
1. Screw the motor_frame_lid to the STS3215-12v motor with the 4 M2x6mm tapping screws. 
2. Attach the drive_arm to the motor mount of the STS3215-12v with 5 M3x6mm pan head bolts.
3. Install the gripper_rail by screwing it to the motor_frame_lid with 2 M3x16mm bolts.
4. Press 2 M3 nuts into each finger_base in the hexagonal holes.
5. On each finger_base on the bottom attach the link by using an M3x8 flat head bolt. Do not screw this tightly the link needs to be able to rotate freely.
6. [Optional] - Apply some grease on the gripper rail and internal guide of the finger_base. 
7. Slide the assembled finger_bases onto the gripper rail and screw the oother end of the link into its respective hole on the drive_arm with 2 M3x8 flat head bolts.
   
https://github.com/user-attachments/assets/474c8fa1-2106-462c-abc5-244546f88bd4

### 2. Finger Assembly 
| M2.5x6mm flat head bolts |
|:---------------------:|
| 2 |
1. Slide the TPU fingerpad onto the finger. 
2. Stretch the side gap of the fingerpad to place the M2.5x6mm flat head bolt.
3. Using the small hole on the front of the fingerpad insert an allen key to screw the bolt.
   
https://github.com/user-attachments/assets/52375548-0213-4d06-9e01-084109e3a1eb


### 3. Installing Fingers
| M3x12mm bolts |
|:---------------------:|
| 4 |

Each assembled finger is attached with 2 M3x12mm bolts onto the finger_base.

https://github.com/user-attachments/assets/88bc35f4-bdb3-4d58-8be9-e6ed19c60cb1


### 4. Gripper Bottom Half Assembly
| M3 nuts | M3x6mm pan head bolt  | M3x12mm bolts |
|:---------------------:|:---------------------:|:---------------------:|
| 2 | 5 | 4 |
1. Press 2 M3 nuts into the motor_frame in the hexagonal holes on the protruding tab.
2. Using 5 M3x6mm pan head bolt screw the motor_frame to the wrist motor mount of the S101 arm.
3. With 4 M3x12mm bolts screw the gripper top half assembly to the motor_frame.

https://github.com/user-attachments/assets/be5841ad-a421-4c08-b0a4-fce5411fe9f8

### 5. Camera Mount Assembly
| M2.5x10mm bolts | M2.5 nuts  |
|:---------------------:|:---------------------:|
| 4 | 8 |
1. The U20CAM-1080p-1 camera is mounted to the camera_mount wiht 4 M2.5x10mm bolts and 4 M2.5 nuts.
2. on the same bolts slide the camera_back_lid on to the excess thread and use 4 more M2.5 nuts to secure the lid in place. 

https://github.com/user-attachments/assets/5b401d8d-8fec-43a5-8f7b-e2b842b9f942

### 6. Intalling Camera Mount
| M3x8mm bolts |
|:---------------------:|
| 2 |

The camera mount assembly is attached with 2 M3x8mm bolt

https://github.com/user-attachments/assets/6c010e97-d51d-42a8-8a83-e475865931f7



