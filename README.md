# zcLin

**Robotics · Perception & Control**

I’m pursuing an MSc in Computer Control and Automation at **Nanyang Technological University, Singapore**. I study control systems, robotics and intelligent sensors, with a particular interest in vision-guided manipulation.

I earned my B.Eng. in Mechanical Design, Manufacturing and Automation through a joint program between **Beijing University of Chemical Technology** and the **University of Detroit Mercy**. As an undergraduate, I designed the cam steering mechanism for a [solar-powered car](https://github.com/zcLin-03/solar-car-cam-steering), optimized the cam profile in MATLAB and simulated the car’s path in SOLIDWORKS.

For my [final-year project](https://github.com/zcLin-03/plant-object-detection), I built a vision system to detect and count maize tassels and rice panicles under uneven lighting and partial occlusion. For a [tobacco harvesting robot](https://github.com/zcLin-03/tobacco-harvesting-vision), I combined YOLOv8-Pose keypoints with synchronized RGB-D data in ROS to estimate leaf positions in 3D for gripper alignment.

**Robotics & software** · Python, C++, ROS, ROS 2, OpenCV, PyTorch  
**Modeling & design** · MATLAB, SOLIDWORKS, AutoCAD

[Engineering portfolio](https://github.com/zcLin-03/robotics-portfolio) · [Nightingale healthcare software](#featured-project--nightingale)

## Selected projects

| [Solar car · cam steering](https://github.com/zcLin-03/solar-car-cam-steering) | [Dolphin arm · servo linkage](https://github.com/zcLin-03/dolphin-arm-belt-fixture) |
|:---:|:---:|
| [<img src="https://raw.githubusercontent.com/zcLin-03/solar-car-cam-steering/17e6c4967d28df93e512d003b392735e14543211/assembly.png" width="600" alt="Solar car assembly in SOLIDWORKS 2024">](https://github.com/zcLin-03/solar-car-cam-steering) | [<img src="https://raw.githubusercontent.com/zcLin-03/dolphin-arm-belt-fixture/2e362befa82a5cb79a25f4180776ec534c4cca28/assembly.png" width="600" alt="Dolphin arm assembly in SOLIDWORKS 2024">](https://github.com/zcLin-03/dolphin-arm-belt-fixture) |
| [SOLIDWORKS · 30 files](https://github.com/zcLin-03/solar-car-cam-steering/releases/download/cad-v1.0/solar-car-solidworks.zip) | [SOLIDWORKS · 57 files](https://github.com/zcLin-03/dolphin-arm-belt-fixture/releases/download/cad-v1.0/dolphin-arm-solidworks.zip) |

| Project | Engineering work | Evidence |
| --- | --- | --- |
| [Tobacco harvesting robot](https://github.com/zcLin-03/tobacco-harvesting-vision) | Converted YOLO stem detections and RGB-D depth into camera coordinates and alignment signals. | [Offline ROS logic](https://github.com/zcLin-03/tobacco-harvesting-vision/blob/main/localize.py) |
| [Solar car](https://github.com/zcLin-03/solar-car-cam-steering) | A 40:1 gear train drives a steering cam. The car averaged 3.89 J/m and won the Beijing Special Prize. | [Cam and drivetrain](https://github.com/zcLin-03/solar-car-cam-steering#how-the-steering-works) |
| [Plant detection](https://github.com/zcLin-03/plant-object-detection) | Compared preprocessing and attention modules for maize and rice. The full detector reached 86.6% mAP50 on both datasets. | [Ablation data](https://github.com/zcLin-03/plant-object-detection/blob/main/detection.csv) |
| [Diffusion path planning](https://github.com/zcLin-03/maze2d-diffusion-planning) | Tested 50 Maze2D requests. Two of 48 accepted plans lost clearance in execution, and two requests were rejected. | [Trajectory analysis](https://github.com/zcLin-03/maze2d-diffusion-planning/blob/main/analyze.py) |
| [UR5 pick and place](https://github.com/zcLin-03/ur5-gazebo-pick-place) | Evaluated gripper contact and release in Gazebo. Both blocks landed within 3.4 mm of their targets in one run. | [Simulation replay](https://github.com/zcLin-03/ur5-gazebo-pick-place/blob/main/pick-place.gif) |
| [Dolphin arm](https://github.com/zcLin-03/dolphin-arm-belt-fixture) | The 264 mm timing belt needs 52.76 mm between pulley centers, within the fixture’s 51–56 mm range. | [3D fixture](https://github.com/zcLin-03/dolphin-arm-belt-fixture/blob/main/fixture.stl) |

[![Maze2D controller overshoot compared with the planned trajectory](https://raw.githubusercontent.com/zcLin-03/maze2d-diffusion-planning/main/clearance.png)](https://github.com/zcLin-03/maze2d-diffusion-planning)

## Engineering background

- **Software development internship · CATL** · Automated service availability checks and resolved software dependency conflicts.
- **Mechanical design** · Sized hydraulic actuators for a robotic leg and designed a two-stage spur gear reducer, including shaft and bearing checks.
- **Mathematical modeling** · National Second Prize, 2025 National Undergraduate Mathematical Modeling Competition.

## Nightingale · Healthcare software engineering

### Nightingale NTU Mentorship Programme

I worked on backend reliability, data integrity and AI evaluation. **Would our tests catch a broken safeguard?** That question shaped much of my work.

- **PostgreSQL and CI.** I wrote automated access-control tests and used mutation testing to check that the tests failed when I deliberately weakened a safeguard in an isolated environment.
- **Data contracts.** I translated integration requirements into JSON Schemas and executable Python tests. I also designed an approach to preserving record history and wrote SQL tests for corrections, retries and concurrent writes.
- **AI evaluation.** I built synthetic regression tests for source citations. For example, when two quotes come from the same document, the evaluator should check both, regardless of their order.
- **Workflow design and verification.** I helped build a nursing handover demo that showed open tasks, the person responsible for each next action and the supporting notes. I also independently checked browser workflows and documented reproducible steps for other engineers.

### Public project · 72-hour engineering challenge

**Can a clinician tell exactly what they approved, even after a source note changes?**

For a 72-hour engineering challenge, I extended a supplied clinical workspace with source-linked review, version-bound approval and a simulated delivery workflow. When a delivery response is lost, the system records an unknown outcome and prevents an automatic resend.

[Explore the submitted code](https://github.com/zcLin-03/nightingale-clinic-build/tree/bc7156950884e66ee1f8417da4369b7f99a1679a) · [Technical brief (PDF)](https://github.com/zcLin-03/nightingale-clinic-build/blob/bc7156950884e66ee1f8417da4369b7f99a1679a/docs/delivery/initial/Nightingale-Technical-Brief-v5.pdf)

**Stack** · Python, FastAPI, PostgreSQL, SQLModel, React, TypeScript

#### What I built on the supplied workspace

| Engineering problem | My approach |
| --- | --- |
| Conflicting allergy statements | Keep each statement linked to its source. Invalidate the earlier confirmation when the source changes. |
| Instructions change after review | Bind the approval receipt to the exact instruction and source versions the clinician saw. |
| A delivery response goes missing | Preserve the attempt and link any approved correction to its original payload. |

#### Verification and limits

I exercised consultation review, patient guidance and a limited assisted-access flow in Microsoft Edge with synthetic data. Speech input and message delivery were simulated.

[Read the scenario assessment and limitations](https://github.com/zcLin-03/nightingale-clinic-build/blob/bc7156950884e66ee1f8417da4369b7f99a1679a/docs/delivery/initial/Nightingale-Technical-Brief-v5.md)
