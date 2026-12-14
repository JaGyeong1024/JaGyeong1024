<div align="center">

<img src="assets/header.svg" alt="Jagyeong Gu - Multi-modal sensor fusion & edge deployment for autonomous driving" width="820" />

</div>

<br>

---

## 🔬 Research Interests

<img src="https://img.shields.io/badge/ML--based%20Multi--Modal%20Sensor%20Fusion%20(Camera%20%C2%B7%20LiDAR%20%C2%B7%20Radar)-2E4560?style=for-the-badge" height="32" /><br>
<img src="https://img.shields.io/badge/Edge%20Deployment-2F4A3A?style=for-the-badge" height="32" />
&nbsp;<img src="https://img.shields.io/badge/Inference%20Optimization-433C57?style=for-the-badge" height="32" />
&nbsp;<img src="https://img.shields.io/badge/Digital%20Twin-5A3B35?style=for-the-badge" height="32" />

---

## 🏆 Awards & Honors

| Year | Competition | Result | Role |
|---|---|---|---|
| 2026 | [5th Chungbuk AI Achievement Presentation](https://github.com/JaGyeong1024/Multi-Rover-Localization-and-Factory-Control) <sub>Chungbuk AI Industry Association</sub> | [**3rd place** (장려상)](assets/awards/2026-chungbuk-ai-achievement-presentation.pdf) | Team&nbsp;lead |
| 2026 | [Capstone Design Competition](https://github.com/JaGyeong1024/Multi-Rover-Localization-and-Factory-Control) <sub>CBNU · College of Electrical &amp; Computer Engineering</sub> | [**2nd place** (최우수상)](assets/awards/2026-capstone-design.pdf) | Team&nbsp;lead |
| 2026 | [HL FMA 2026 (Future Mobility Award)](https://github.com/JaGyeong1024/2026-HL-FMA-VTD) <sub>Simulation track · HL Mando · HL Klemove · KoROAD</sub> | [**Encouragement Award** (장려상)](assets/awards/2026-hl-fma.pdf) | Team&nbsp;lead |
| 2026 | [SEA:ME Hackathon](https://github.com/JaGyeong1024/SEA-ME-Hackathon-Clothoid-S) | [**Technology Award** (기술상)](assets/awards/2026-seame-hackathon.pdf) | Team&nbsp;lead |
| 2025 | Autonomous Driving Racing Competition <sub>CBNU · intramural</sub> | [**1st place** (최우수상)](assets/awards/2025-autonomous-driving-racing.pdf) | Perception&nbsp;lead |
| 2025 | [4th International Student EV Autonomous Driving Competition](https://github.com/JaGyeong1024/2025-Clothoid-R-Perception-JEJU) | [**2nd place** · Jeju Nat'l Univ. President's Award](assets/awards/2025-international-student-ev-autonomous-driving.pdf) | Perception&nbsp;lead |
| 2024 | [AUTORACE](https://github.com/JaGyeong1024/2024-AUTORACE) | [**1st place** · Minister of Education Award](assets/awards/2024-autorace.pdf) | Member |
| 2024 | Autonomous Robot Race | [**2nd place** (최우수상)](assets/awards/2024-autonomous-robot-race.pdf) | Member |

**Honors** · 2026 [KSAE President's Award](assets/awards/2026-ksae-presidents-award.pdf) (한국자동차공학회장상) <sub>Korean Society of Automotive Engineers · for academic excellence in automotive engineering</sub>

---

## 🚗 Projects

**[Clothoid-R Perception 2026](https://github.com/JaGyeong1024/2026-Clothoid-R-Perception)** <sub>2026.05. ~ 2026.10. · 1/2-scale EV</sub> - Perception lead: restructured the team's ROS perception stack into camera YOLO, Livox-camera fusion, Livox-only and Velodyne BEV channels, each assigned to a requirement as primary, secondary or fallback; Livox Horizon ground segmentation shared by the C++ and Python nodes for dense static obstacles such as cone walls; profiling-driven latency and CPU reduction without changing outputs; a recording and resource-monitoring harness; a Docker environment for the team.<br>
`ROS` · `LiDAR` · `Camera-LiDAR Fusion` · `Docker`

**[HL FMA 2026 (Future Mobility Award)](https://github.com/JaGyeong1024/2026-HL-FMA-VTD)** <sub>2026.08.13. ~ 2026.09.12. · Simulation</sub> - Team lead, system architecture and Autoware integration: an Autoware stack driving in the VTD simulator over a custom ROS 2 `vtd_autoware_bridge`, with route injection, traffic-light handling, a control watchdog and mock regression tests. Encouragement Award (장려상).<br>
`Autoware` · `ROS 2` · `VTD`

**[SEA:ME Hackathon 2026](https://github.com/JaGyeong1024/SEA-ME-Hackathon-Clothoid-S)** <sub>2026.07.14. ~ 2026.07.16.</sub> - Team lead, system architecture and perception for a camera-only scale car on a Telechips TOPST board: sign, lane and ArUco detectors in a single ROS 2 perception node with a control watchdog; YOLO26 pruned and INT8-quantized with ONNX Runtime for CPU-only on-board inference. Technology Award.<br>
`ROS 2 Humble` · `YOLO26` · `ONNX Runtime` · `Telechips`

**[Emergency Vehicle Warning System](https://github.com/JaGyeong1024/Satellite-Navigation-System-Project)** <sub>2026.04. ~ 2026.05.</sub> - Course project (Satellite Navigation Systems), team lead: warns when an emergency vehicle is approaching in the same lane behind, from RTK / DGPS trajectories logged with a u-blox ZED-F9P and replayed on a map.<br>
`GNSS / RTK` · `u-blox ZED-F9P` · `Python`

**[Multi-Rover Factory Control](https://github.com/JaGyeong1024/Multi-Rover-Localization-and-Factory-Control)** <sub>2025.09. ~</sub> - Capstone design, team lead: host-side localization for a leader-follower rover fleet, fusing UWB, ceiling-camera (YOLO11n-OBB) and IMU with an EKF, a Digital Twin control dashboard, and host-rover time sync and ROS 2 interfaces. 2nd place (최우수상) at the Capstone Design Competition, 3rd place (장려상) at the Chungbuk AI Achievement Presentation.<br>
`ROS 2 Humble` · `EKF` · `UWB · Camera · IMU`

**KSAE FSD 2025** <sub>2025.09. ~ 2025.11. · Simulation</sub> - Perception: camera-LiDAR detection and fusion for the team's autonomous vehicle.<br>
`Camera-LiDAR Fusion`

**[Sensor Fusion Performance Comparison](https://github.com/JaGyeong1024/UROP-Sensor-Fusion-Performance-Comparison)** <sub>2025.03. ~ 2025.06.</sub> - Independent UROP study comparing early, mid and late camera-LiDAR fusion for multi-object tracking on KITTI with a SORT tracker.<br>
`PyTorch` · `KITTI` · `Camera-LiDAR`

---

## 🛠 Tools I use

<div align="center">

<table>
  <tr>
    <th align="right">Language</th>
    <td>
      <img src="https://img.shields.io/badge/Python-2E4560?style=for-the-badge&logo=python&logoColor=white" />
      <img src="https://img.shields.io/badge/C%2B%2B-243447?style=for-the-badge&logo=cplusplus&logoColor=white" />
    </td>
  </tr>
  <tr>
    <th align="right">AI / ML</th>
    <td>
      <img src="https://img.shields.io/badge/PyTorch-5A3B35?style=for-the-badge&logo=pytorch&logoColor=white" />
      <img src="https://img.shields.io/badge/ONNX-243447?style=for-the-badge&logo=onnx&logoColor=white" />
      <img src="https://img.shields.io/badge/OpenCV-27453F?style=for-the-badge&logo=opencv&logoColor=white" />
      <img src="https://img.shields.io/badge/NumPy-433C57?style=for-the-badge&logo=numpy&logoColor=white" />
      <img src="https://img.shields.io/badge/Weights%20%26%20Biases-54502F?style=for-the-badge&logo=weightsandbiases&logoColor=white" />
    </td>
  </tr>
  <tr>
    <th align="right">Robotics</th>
    <td>
      <img src="https://img.shields.io/badge/ROS%202%20Humble%20%2F%20Jazzy-22314E?style=for-the-badge&logo=ros&logoColor=white" />
      <img src="https://img.shields.io/badge/ROS%20Noetic-243447?style=for-the-badge&logo=ros&logoColor=white" />
      <img src="https://img.shields.io/badge/Autoware-2E4560?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIj48cGF0aCBkPSJNMTIgMkwyMC4zIDYuOVYxNi45TDEyIDIyIDMuNyAxNi45VjYuOVoiIHN0cm9rZS13aWR0aD0iMiIvPjxwYXRoIGQ9Ik0xMiAyTDMuNyAxNi45TTEyIDJsOC4zIDE0LjlNMy43IDE2LjloMTYuNiIgc3Ryb2tlLXdpZHRoPSIwLjkiLz48cGF0aCBkPSJNMy43IDE2LjlMMTIgMTEuOGw4LjMgNS4xIiBzdHJva2Utd2lkdGg9IjIiLz48L3N2Zz4%3D" />
    </td>
  </tr>
  <tr>
    <th align="right">Simulation</th>
    <td>
      <img src="https://img.shields.io/badge/VTD-54502F?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHJlY3QgeD0iMiIgeT0iNCIgd2lkdGg9IjIwIiBoZWlnaHQ9IjEzIiByeD0iMiIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiLz48cGF0aCBkPSJNOCAyMWg4TTEyIDE3djRNNiAxM2wzLTQgMyAzIDItMiA0IDMiIGZpbGw9Im5vbmUiIHN0cm9rZT0id2hpdGUiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8%2BPC9zdmc%2B" />
      <img src="https://img.shields.io/badge/MORAI-27453F?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHJlY3QgeD0iMiIgeT0iNCIgd2lkdGg9IjIwIiBoZWlnaHQ9IjEzIiByeD0iMiIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiLz48cGF0aCBkPSJNOCAyMWg4TTEyIDE3djRNNiAxM2wzLTQgMyAzIDItMiA0IDMiIGZpbGw9Im5vbmUiIHN0cm9rZT0id2hpdGUiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8%2BPC9zdmc%2B" />
      <img src="https://img.shields.io/badge/Gazebo-433C57?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHJlY3QgeD0iMiIgeT0iNCIgd2lkdGg9IjIwIiBoZWlnaHQ9IjEzIiByeD0iMiIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiLz48cGF0aCBkPSJNOCAyMWg4TTEyIDE3djRNNiAxM2wzLTQgMyAzIDItMiA0IDMiIGZpbGw9Im5vbmUiIHN0cm9rZT0id2hpdGUiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8%2BPC9zdmc%2B" />
      <!-- <img src="https://img.shields.io/badge/CARLA-2E4560?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHJlY3QgeD0iMiIgeT0iNCIgd2lkdGg9IjIwIiBoZWlnaHQ9IjEzIiByeD0iMiIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiLz48cGF0aCBkPSJNOCAyMWg4TTEyIDE3djRNNiAxM2wzLTQgMyAzIDItMiA0IDMiIGZpbGw9Im5vbmUiIHN0cm9rZT0id2hpdGUiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8%2BPC9zdmc%2B" /> -->
    </td>
  </tr>
  <tr>
    <th align="right">Sensors</th>
    <td>
      <img src="https://img.shields.io/badge/LiDAR-243447?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPGNpcmNsZSBjeD0iNSIgY3k9IjEyIiByPSIxLjYiIGZpbGw9IndoaXRlIi8%2BPHBhdGggZD0iTTggNmE4IDggMCAwIDEgMCAxMk0xMSAzYTExIDExIDAgMCAxIDAgMThNOCAxMmgxMyIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiLz48L3N2Zz4%3D" />
      <img src="https://img.shields.io/badge/Camera-433C57?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHJlY3QgeD0iMyIgeT0iNyIgd2lkdGg9IjE4IiBoZWlnaHQ9IjEzIiByeD0iMi41IiBmaWxsPSJub25lIiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIvPjxjaXJjbGUgY3g9IjEyIiBjeT0iMTMuNSIgcj0iMy41IiBmaWxsPSJub25lIiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIvPjxwYXRoIGQ9Ik04IDdsMS41LTNoNUwxNiA3IiBmaWxsPSJub25lIiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCIvPjwvc3ZnPg%3D%3D" />
      <img src="https://img.shields.io/badge/Radar-2F4A3A?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPGNpcmNsZSBjeD0iMTIiIGN5PSIxMiIgcj0iMiIgZmlsbD0id2hpdGUiLz48cGF0aCBkPSJNMTIgMTJsNi02TTQgMTJhOCA4IDAgMCAxIDgtOE0xIDEyQTExIDExIDAgMCAxIDEyIDFNMTIgMjBhOCA4IDAgMCAwIDgtOE0xMiAyM0ExMSAxMSAwIDAgMCAyMyAxMiIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiLz48L3N2Zz4%3D" />
      <img src="https://img.shields.io/badge/GNSS%20%2F%20RTK-54502F?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHJlY3QgeD0iOSIgeT0iOSIgd2lkdGg9IjYiIGhlaWdodD0iNiIgcng9IjEiIHRyYW5zZm9ybT0icm90YXRlKDQ1IDEyIDEyKSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiLz48cGF0aCBkPSJNMyA4bDQgNE04IDNsNCA0TTIxIDE2bC00LTRNMTYgMjFsLTQtNE00IDIwYTYgNiAwIDAgMSAwLTgiIGZpbGw9Im5vbmUiIHN0cm9rZT0id2hpdGUiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8%2BPGNpcmNsZSBjeD0iNCIgY3k9IjIwIiByPSIxLjIiIGZpbGw9IndoaXRlIi8%2BPC9zdmc%2B" />
    </td>
  </tr>
  <tr>
    <th align="right">Datasets</th>
    <td>
      <img src="https://img.shields.io/badge/nuScenes-5A3B35?style=for-the-badge" />
      <img src="https://img.shields.io/badge/KITTI-54502F?style=for-the-badge" />
    </td>
  </tr>
  <tr>
    <th align="right">Edge Device</th>
    <td>
      <img src="https://img.shields.io/badge/Jetson%20AGX%20Orin%20%2F%20Orin%20Nano-2F4A3A?style=for-the-badge&logo=nvidia&logoColor=white" />
      <img src="https://img.shields.io/badge/Telechips-243447?style=for-the-badge" />
    </td>
  </tr>
  <tr>
    <th align="right">Infra / OS</th>
    <td>
      <img src="https://img.shields.io/badge/Docker-2E4560?style=for-the-badge&logo=docker&logoColor=white" />
      <img src="https://img.shields.io/badge/Linux-5A3B35?style=for-the-badge&logo=linux&logoColor=white" />
      <img src="https://img.shields.io/badge/RunPod-433C57?style=for-the-badge" />
      <img src="https://img.shields.io/badge/Vast.ai-27453F?style=for-the-badge" />
    </td>
  </tr>
  <tr>
    <th align="right">Docs / Comm</th>
    <td>
      <img src="https://img.shields.io/badge/Notion-243447?style=for-the-badge&logo=notion&logoColor=white" />
      <img src="https://img.shields.io/badge/draw.io-2E4560?style=for-the-badge&logo=diagramsdotnet&logoColor=white" />
      <img src="https://img.shields.io/badge/Slack-433C57?style=for-the-badge" />
    </td>
  </tr>
</table>

</div>
