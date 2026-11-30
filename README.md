# Lerobot Parallel Gripper
This guide covers a linkage-based parallel gripper designed for the LeRobot SO-101 arms, intended as a fix for the broken or misaligned teeth commonly seen with printed rack-and-pinion parallel grippers.

> **Part of Fixate (accepted for publication in IEEE RA-L, 2026).** This gripper was designed for, and open-sourced as part of, the journal paper
> *Fixate: Gaze-Only Imitation Learning with Attention-Aware Supervisory Control for Assistive Bimanual Robotic Manipulation*,
> accepted for publication in IEEE Robotics and Automation Letters (November 2026). It is the gripper used on both arms of the bimanual SO-101 platform in that work.
> Main project page and code: **[ReubenOB/Fixate-Gaze-Only-Imitation-Learning](https://github.com/ReubenOB/Fixate-Gaze-Only-Imitation-Learning)**

The repository contains:
- CAD (STEP) and STL files
- Build instructions with assembly videos (see below)
<!--
<div align="center">
  <img width="360" alt="Linkage-based parallel gripper with camera mount" src="media/gripper_render.png" />
</div>
-->

<div align="center">
  <table style="border-collapse: collapse; border: none;">
    <tr>
      <td style="border: none; padding: 0 10px;">
        <img alt="597275671-a4ac51f4-5e63-4b8f-9350-29a00eb57094" src="https://github.com/user-attachments/assets/9e10feae-5fa0-44b6-8212-e47129bc82ca" style="height: 360px; width: auto; display: block;" />
      </td>
      <td style="border: none; padding: 0 10px;">
        <img alt="597301678-37e36ed2-608a-4ee2-81a6-71ebc8764cff" src="https://github.com/user-attachments/assets/c4da5555-7f9b-423c-abad-3324cd790bb3" style="height: 360px; width: auto; display: block;" />
      </td>
    </tr>
  </table>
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

<p align="center"><img src="media/gripper_top_half_assembly.gif" width="640" alt="Gripper top half assembly"></p>

▶️ [Full-quality video (with audio)](assembly%20video/gripper_top_half_assembly.mp4)

### 2. Finger Assembly 
| M2.5x6mm flat head bolts |
|:---------------------:|
| 2 |
1. Slide the TPU fingerpad onto the finger. 
2. Stretch the side gap of the fingerpad to place the M2.5x6mm flat head bolt.
3. Using the small hole on the front of the fingerpad insert an allen key to screw the bolt.

<p align="center"><img src="media/finger_assembly.gif" width="640" alt="Finger assembly"></p>

▶️ [Full-quality video (with audio)](assembly%20video/finger_assembly.mp4)


### 3. Installing Fingers
| M3x12mm bolts |
|:---------------------:|
| 4 |

Each assembled finger is attached with 2 M3x12mm bolts onto the finger_base.

<p align="center"><img src="media/Installing_Fingers.gif" width="640" alt="Installing fingers"></p>

▶️ [Full-quality video (with audio)](assembly%20video/Installing_Fingers.mp4)


### 4. Gripper Bottom Half Assembly
| M3 nuts | M3x6mm pan head bolt  | M3x12mm bolts |
|:---------------------:|:---------------------:|:---------------------:|
| 2 | 5 | 4 |
1. Press 2 M3 nuts into the motor_frame in the hexagonal holes on the protruding tab.
2. Using 5 M3x6mm pan head bolt screw the motor_frame to the wrist motor mount of the S101 arm.
3. With 4 M3x12mm bolts screw the gripper top half assembly to the motor_frame.

<p align="center"><img src="media/gripper_bottom_assembly.gif" width="640" alt="Gripper bottom half assembly"></p>

▶️ [Full-quality video (with audio)](assembly%20video/gripper_bottom_assembly.mp4)

### 5. Camera Mount Assembly
| M2.5x10mm bolts | M2.5 nuts  |
|:---------------------:|:---------------------:|
| 4 | 8 |
1. The U20CAM-1080p-1 camera is mounted to the camera_mount wiht 4 M2.5x10mm bolts and 4 M2.5 nuts.
2. on the same bolts slide the camera_back_lid on to the excess thread and use 4 more M2.5 nuts to secure the lid in place. 

<p align="center"><img src="media/camera_mount_assembly.gif" width="640" alt="Camera mount assembly"></p>

▶️ [Full-quality video (with audio)](assembly%20video/camera_mount_assembly.mp4)

### 6. Intalling Camera Mount
| M3x8mm bolts |
|:---------------------:|
| 2 |

The camera mount assembly is attached with 2 M3x8mm bolt

<p align="center"><img src="media/camera_mount_install.gif" width="640" alt="Installing camera mount"></p>

▶️ [Full-quality video (with audio)](assembly%20video/camera_mount_install.mp4)

## Citation

If you use this gripper, please cite the Fixate paper:

```bibtex
@article{obrien2026fixate,
  title   = {Fixate: Gaze-Only Imitation Learning with Attention-Aware Supervisory
             Control for Assistive Bimanual Robotic Manipulation},
  author  = {O'Brien, Reuben and de Lange, Rudy De-Xin and Gao, Geng and
             Liarokapis, Minas and Aragon-Camarasa, Gerardo and Gerez, Lucas},
  journal = {IEEE Robotics and Automation Letters},
  year    = {2026}
}
```

ARARA Lab, James Watt School of Engineering, University of Glasgow.

## License

Released under the [Apache License 2.0](LICENSE), the same licence as the SO-ARM100 / SO-101 hardware.
