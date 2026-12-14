# Junhyeong Kwon

Robotics Software Engineer | robot audition and deep-learning perception, SLAM and navigation, embedded control

[Website](https://kwon-junhyeong.github.io/) | [Portfolio (PDF)](https://github.com/Kwon-Junhyeong/Kwon-Junhyeong/blob/main/Kwon_Portfolio_EN.pdf) | [LinkedIn](https://www.linkedin.com/in/junhyeong-kwon/) | meoruu00@gmail.com

- **Robot audition:** At the KIST AI and Robotics Institute (Humanoid Research Center), I worked on robot audition for human-robot interaction using 4-channel microphone arrays. The work included deep-learning direction-of-arrival estimation and speech separation, tested on a humanoid robot.
- **Robotics and embedded systems:** I have also built ROS 2 robots with SLAM and navigation, STM32 motor-control firmware, and FPGA accelerators.
- **Education:** B.S. in Electrical and Electronics Engineering at Chung-Ang University, expected February 2027.

## Open-source tools

| Tool | What it does | Links |
|---|---|---|
| stl2bem | Transfer functions of microphones on a rigid body from its STL mesh with the boundary element method, solved once per microphone instead of once per direction | [Code](https://github.com/Kwon-Junhyeong/stl2bem), [PyPI](https://pypi.org/project/stl2bem/), [DOI](https://doi.org/10.5281/zenodo.24376763) |
| diffractroom | Multichannel room impulse responses from 2D floor plans, with the edge diffraction that carries sound through doors and around corners to microphones out of sight of the source | [Code](https://github.com/Kwon-Junhyeong/diffractroom), [PyPI](https://pypi.org/project/diffractroom/), [FDTD benchmark](https://doi.org/10.5281/zenodo.25121119) |

## Research code

| Project | What it does | Links |
|---|---|---|
| Geometry-initialized self-calibration of microphone arrays on rigid bodies | Transfer functions computed from the body's geometry and channel responses learned from its own unlabeled recordings, with no trained model. Code for the paper submitted to IEEE Signal Processing Letters. | [geometry-initialized-self-calibration](https://github.com/Kwon-Junhyeong/geometry-initialized-self-calibration) |
| Sound source localization on a robot body | Speaker direction and speech separation with 4 microphones on a robot body (KIST AI and Robotics Institute) | [robot-body-sound-localization](https://github.com/Kwon-Junhyeong/robot-body-sound-localization), [Case study](https://kwon-junhyeong.github.io/robot-body-sound-localization/) |
| Localization without measured or labeled acoustic data | Body response computed from CAD and channel delays estimated from unlabeled audio, with no trained model | [calibration-free-sound-localization](https://github.com/Kwon-Junhyeong/calibration-free-sound-localization) |
| Conformal prediction for sound source localization | A region that contains the true direction with a chosen probability | [conformal-sound-localization](https://github.com/Kwon-Junhyeong/conformal-sound-localization) |
| Audiovisual sound event localization | DCASE 2026 Task 3 audiovisual track: low-threshold detection, a learned reranker, and dense mask output. 3rd place in the ranking, highest AP75 of 15 systems. | [audiovisual-sound-event-localization](https://github.com/Kwon-Junhyeong/audiovisual-sound-event-localization) |

## Robots and embedded systems

| Project | What it does | Links |
|---|---|---|
| Generative survivor search | Disaster-site search robot without a prior map: generated maps of the unseen space, weighted by what it hears (ROS 2, Jetson Orin Nano). Dean's Award, 2026 CAU Engineering Fair. | [generative-survivor-search](https://github.com/Kwon-Junhyeong/generative-survivor-search), [Case study](https://kwon-junhyeong.github.io/generative-survivor-search/) |
| Smart indoor walker | Maps a room with LiDAR, drives to a clicked goal, and lifts its seat (ROS 2, Nav2). Top Excellence Award, 2025 SDGs Social Problem-Solving Competition. | [smart-indoor-walker](https://github.com/Kwon-Junhyeong/smart-indoor-walker), [Case study](https://kwon-junhyeong.github.io/smart-indoor-walker/) |
| Live captioning device | Tabletop device that labels each caption with its speaker (ROS 2, Jetson Orin Nano) | [live-caption-device](https://github.com/Kwon-Junhyeong/live-caption-device) |
| Face-tracking gimbal | Two-axis camera gimbal with closed-loop FOC firmware on an STM32 | [tracking-gimbal-foc](https://github.com/Kwon-Junhyeong/tracking-gimbal-foc) |
| LiDAR scan-matching accelerator | Gauss-Newton scan matching on an FPGA (Verilog, ZCU104) | [scan-matching-accelerator](https://github.com/Kwon-Junhyeong/scan-matching-accelerator) |
| YOLO object detection accelerator | YOLOv2 CNN accelerator on an Artix-7 FPGA (Verilog, Nexys A7-100T). 3rd Place, 2026 Deep Learning Hardware Design Contest. | [yolo-fpga-accelerator](https://github.com/Kwon-Junhyeong/yolo-fpga-accelerator) |
| Lane-following car | Camera-only lane following with an offloaded detector and a course state machine (Raspberry Pi). Excellence Award, 2025 Autonomous Driving Contest. | [lane-following-car](https://github.com/Kwon-Junhyeong/lane-following-car) |

## Contact

meoruu00@gmail.com | [LinkedIn](https://www.linkedin.com/in/junhyeong-kwon/)
