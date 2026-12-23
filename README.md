# Zhanchen Lin

I have a background in mechanical engineering and work on robotics, control and computer vision. I’m also interested in backend systems, data infrastructure and reliable healthcare software.

[Robotics portfolio](https://github.com/2339608419/robotics-portfolio) · [Nightingale healthcare software](#featured-project--nightingale)

## Robotics and computer vision

| Project | What I tested | Tools |
| --- | --- | --- |
| [Motion planning](https://github.com/2339608419/robotics-portfolio#motion-planning) | All 48 selected plans cleared the wall buffer. Why did two executions cross it? | Python, MuJoCo, Diffuser |
| [Pick and place](https://github.com/2339608419/robotics-portfolio#robot-manipulation) | How close did two blocks land to their targets in a contact simulation? | ROS 2, Gazebo, UR5 |
| [Plant detection](https://github.com/2339608419/robotics-portfolio#plant-detection) | Which component mattered most for detecting maize tassels and rice panicles? | PyTorch, OpenCV |

[![Plan and execution in Maze2D, with a close-up of the controller overshooting a turn](https://raw.githubusercontent.com/2339608419/robotics-portfolio/main/clearance.png)](https://github.com/2339608419/robotics-portfolio#motion-planning)

[Inspect the trajectory](https://github.com/2339608419/robotics-portfolio/blob/main/trace.json) · [Watch the robot demo](https://github.com/2339608419/robotics-portfolio#robot-manipulation) · [Run the Python checks](https://github.com/2339608419/robotics-portfolio#run-the-checks)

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
