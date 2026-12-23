# Zhanchen Lin · zcLin

**Robotics, control and computer vision** · Singapore

I’m pursuing an MSc in Computer Control and Automation at **Nanyang Technological University**. I work on how robots sense a target and move toward it, from estimating a plant stem’s 3D position to checking whether a controller follows a planned path.

I studied Mechanical Design, Manufacturing and Automation in the joint B.Eng. program at **Beijing University of Chemical Technology** and the **University of Detroit Mercy**. During my software development internship at **CATL**, I resolved dependency conflicts and automated service availability checks.

**Tools** · Python, C++, MATLAB, ROS, ROS 2, OpenCV, PyTorch, SOLIDWORKS and AutoCAD

[Engineering portfolio](https://github.com/2339608419/robotics-portfolio) · [Nightingale healthcare software](#featured-project--nightingale)

## Selected projects

| Project | Engineering work | Evidence |
| --- | --- | --- |
| [Tobacco harvesting robot](https://github.com/2339608419/tobacco-harvesting-vision) | Converted YOLO stem detections and RGB-D depth into camera coordinates and alignment signals. | [Offline ROS logic](https://github.com/2339608419/tobacco-harvesting-vision/blob/main/localize.py) |
| [Solar car](https://github.com/2339608419/solar-car-cam-steering) | Designed cam steering with a 40:1 reduction. Our team measured 3.89 J/m and won the Beijing Special Prize. | [Cam and drivetrain](https://github.com/2339608419/solar-car-cam-steering#how-the-steering-works) |
| [Plant detection](https://github.com/2339608419/plant-object-detection) | Compared preprocessing and attention modules for maize and rice. The full detector reached 86.6% mAP50 on both datasets. | [Ablation data](https://github.com/2339608419/plant-object-detection/blob/main/detection.csv) |
| [Diffusion path planning](https://github.com/2339608419/maze2d-diffusion-planning) | Tested 50 Maze2D requests. Two of 48 accepted plans lost clearance in execution, and two requests were rejected. | [Trajectory analysis](https://github.com/2339608419/maze2d-diffusion-planning/blob/main/analyze.py) |
| [UR5 pick and place](https://github.com/2339608419/ur5-gazebo-pick-place) | Evaluated gripper contact and release in Gazebo. Both blocks landed within 3.4 mm of their targets in one run. | [Simulation replay](https://github.com/2339608419/ur5-gazebo-pick-place/blob/main/pick-place.gif) |
| [Dolphin arm](https://github.com/2339608419/dolphin-arm-belt-fixture) | Extended a tutorial build with an adjustable timing belt fixture. Checked the 51–56 mm travel against the belt geometry. | [3D fixture](https://github.com/2339608419/dolphin-arm-belt-fixture/blob/main/fixture.stl) |

[![Maze2D controller overshoot compared with the planned trajectory](https://raw.githubusercontent.com/2339608419/maze2d-diffusion-planning/main/clearance.png)](https://github.com/2339608419/maze2d-diffusion-planning)

## Engineering background

- **Mechanical design** · Sized hydraulic actuators for a robotic leg and designed a two-stage spur gear reducer, including shaft and bearing checks.
- **Mathematical modeling** · National Second Prize, 2025 National Undergraduate Mathematical Modeling Competition.

## Featured project · Nightingale

**Can a clinician tell exactly what they approved, even after a source note changes?**

For a 72-hour engineering challenge, I extended a supplied clinical workspace with source-linked review, version-bound approval and a simulated delivery workflow. When a delivery response is lost, the system records an unknown outcome and prevents an automatic resend.

[Explore the submitted code](https://github.com/2339608419/nightingale-clinic-build/tree/bc7156950884e66ee1f8417da4369b7f99a1679a) · [Technical brief (PDF)](https://github.com/2339608419/nightingale-clinic-build/blob/bc7156950884e66ee1f8417da4369b7f99a1679a/docs/delivery/initial/Nightingale-Technical-Brief-v5.pdf)

**Stack** · Python, FastAPI, PostgreSQL, SQLModel, React, TypeScript

### What I built on the supplied workspace

| Engineering problem | My approach |
| --- | --- |
| Conflicting allergy statements | Keep each statement linked to its source. Invalidate the earlier confirmation when the source changes. |
| Instructions change after review | Bind the approval receipt to the exact instruction and source versions the clinician saw. |
| A delivery response goes missing | Preserve the attempt and link any approved correction to its original payload. |

### Verification and limits

I exercised consultation review, patient guidance and a limited assisted-access flow in Microsoft Edge with synthetic data. Speech input and message delivery were simulated.

[Read the scenario assessment and limitations](https://github.com/2339608419/nightingale-clinic-build/blob/bc7156950884e66ee1f8417da4369b7f99a1679a/docs/delivery/initial/Nightingale-Technical-Brief-v5.md)
