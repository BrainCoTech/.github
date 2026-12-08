<!-- BrainCo Open Ecosystem -->
<p align="center">
  <img src="https://raw.githubusercontent.com/BrainCoTech/.github/main/profile/images/logo.png" height="60" alt="BrainCo Logo">
</p>

<p align="center">
  BrainCo is a technology company specializing in <b>robotic dexterous hands</b> and <b>neural interface devices</b>.<br>
  This GitHub organization hosts our open-source SDKs, examples, and development resources.
</p>

<p align="center">
  <a href="https://www.brainco.cn"><img src="https://img.shields.io/badge/Website-brainco.cn-blue?style=flat" alt="Website"></a>
</p>

---

<!-- Hero: Revo Dexterous Hand -->
<!-- <p align="center">
  <img src="https://raw.githubusercontent.com/BrainCoTech/.github/main/profile/images/revo2.png" width="280" alt="Revo 2 Intelligent Dexterous Hand">
</p> -->

<h3 align="center">🦾 Revo Intelligent Dexterous Hand</h3>

<p align="center">
  Industrial-grade dexterous hand for robotic manipulation.
</p>

<p align="center">
  <a href="https://www.brainco-hz.com/docs/revolimb-hand/"><b>📖 Documentation</b></a>
</p>


## 🤖 Dexterous Hand — Open Source Projects

<table>
  <thead>
    <tr>
      <th>Category</th>
      <th>Project</th>
    </tr>
  </thead>
  <tbody>
    <!-- ===== SDK & Examples ===== -->
    <tr>
      <td colspan="1" rowspan="2" align="center">
        <b>SDK</b>
      </td>
      <td>
        <a href="https://github.com/BrainCoTech/brainco-revo3-sdk">Revo3 Hand SDK</a><br>
        Python &amp; C/C++ examples for Revo 3.
      </td>
    </tr>
    <tr>
      <td>
        <a href="https://github.com/BrainCoTech/brainco-hand-sdk">Revo2 Hand SDK</a><br>
        Python &amp; C/C++ examples for Revo 2 / Revo 1, Control Glove, and EMG Armband.
      </td>
    </tr>
    <!-- ===== Firmware ===== -->
    <tr>
      <td align="center">
        <b>Firmware</b>
      </td>
      <td>
        <a href="https://github.com/BrainCoTech/revo-hand-firmware">Revo Hand Firmware</a><br>
        Firmware releases for Revo 2 (Basic / Advanced / Tactile) and the Revo 3 main controller. Supported update protocols vary by model.
      </td>
    </tr>
    <!-- ===== Digital Assets ===== -->
    <tr>
      <td colspan="1" rowspan="3" align="center">
        <b>Digital Assets</b>
      </td>
      <td>
        <a href="https://github.com/BrainCoTech/brainco-description">BrainCo Description</a><br>
        URDF assets and conversion tools for Revo 2, Revo 3, and robotic arms. Generate MJCF and USD locally using the <a href="https://github.com/BrainCoTech/brainco-description/blob/main/CONVERSION.md">conversion guide</a>.<br>
        <a href="https://github.com/BrainCoTech/brainco-description/blob/main/RELEASE_NOTES.md#20261025">20261025 release notes</a>
      </td>
    </tr>
    <tr>
      <td>
        <a href="https://github.com/BrainCoTech/revo2_description">Legacy Revo2 URDF for ROS 2</a><br>
        Legacy ROS 2 URDF package for Revo2 compatibility.
      </td>
    </tr>
    <tr>
      <td>
        <a href="https://github.com/BrainCoTech/revo2_description_ros1">Legacy Revo2 URDF for ROS 1</a><br>
        Legacy ROS 1 URDF package for Revo2 compatibility.
      </td>
    </tr>
    <!-- ===== ROS ===== -->
    <tr>
      <td colspan="1" rowspan="4" align="center">
        <b>ROS</b>
      </td>
      <td>
        <a href="https://github.com/BrainCoTech/brainco_revo3_ros2">Revo3 Hand ROS 2 Driver</a><br>
        ROS 2 Humble packages for Revo3 21-DoF hands, including hardware driver, URDF/xacro description, and MIT command controller.
      </td>
    </tr>
    <tr>
      <td>
        <a href="https://github.com/BrainCoTech/brainco_hand_ros2">Revo Hand ROS 2 Driver</a><br>
        ROS 2 driver for Revo 2 / Revo 1 hand control.
      </td>
    </tr>
    <tr>
      <td>
        <a href="https://github.com/BrainCoTech/ros2_control_demos">Revo Hand ROS 2 Control Demos</a><br>
        ROS 2 Control demos for Revo Hand.
      </td>
    </tr>
    <tr>
      <td>
        <a href="https://github.com/BrainCoTech/ethercat_driver_ros2_examples">Revo Hand ROS 2 EtherCAT Driver</a><br>
        EtherCAT driver examples for ROS 2, enabling high-frequency real-time control.
      </td>
    </tr>
    <!-- ===== Simulation ===== -->
    <tr>
      <td rowspan="2" align="center">
        <b>Simulation</b>
      </td>
      <td>
        <a href="https://github.com/BrainCoTech/RevoSim">RevoSim (Tactile Simulation)</a><br>
        Full-hand multimodal tactile simulation based on NVIDIA Isaac Sim, including fingertip visuotactile sensing and whole-hand piezoresistive responses.
      </td>
    </tr>
    <tr>
      <td>
        <a href="https://github.com/BrainCoTech/RevoLab">RevoLab (Reinforcement Learning)</a><br>
        Reinforcement learning environments based on NVIDIA Isaac Lab, and sim-to-real scripts.
      </td>
    </tr>
    <!-- ===== Ecosystem ===== -->
    <tr>
      <td colspan="1" rowspan="5" align="center">
        <b>Ecosystem</b>
      </td>
      <td>
        <a href="https://braincotech.github.io/Revo3-Demos/#collection">Revo3 Demo Showcase</a><br>
        Videos of Revo 3 on real hardware and in simulation, including teleoperation, robot learning, and tactile sensing.
      </td>
    </tr>
    <tr>
      <td>
        <a href="https://github.com/BrainCoTech/unitree-g1-brainco-hand">Revo Hand + Unitree G1</a><br>
        Revo 2 integration with Unitree G1 humanoid (23 DoF Edu and 29 DoF Advanced). Dual-arm and dual-hand ROS 2 control with IK solver.
      </td>
    </tr>
    <tr>
      <td>
        📖 <b>Unitree G1 Guides:</b>
        <a href="https://www.brainco-hz.com/docs/revolimb-hand/ecology/unitree.html">Demo</a>
        · <a href="https://www.brainco-hz.com/docs/revolimb-hand/ecology/unitree_tutorial.html">Tutorial</a>
        · <a href="https://www.brainco-hz.com/docs/revolimb-hand/ecology/unitree_faq.html">FAQ</a>
      </td>
    </tr>
    <tr>
      <td>
        📖 <b>Robot Arm:</b><br>
        <a href="https://www.brainco-hz.com/docs/revolimb-hand/ecology/mechanical_revo2.html">Revo Hand + 6 DoF Arm (Revo 2)</a><br>
        <a href="https://www.brainco-hz.com/docs/revolimb-hand/ecology/mechanical_revo1.html">Revo Hand + 6 DoF Arm (Revo 1)</a><br>
        Video demos and example code for hand-arm integration.<br>
        <a href="https://github.com/BrainCoTech/revo2_demos">Revo 2 Robotic Arm Demos</a><br>
        Example code for barcode scanning, vision-guided pouring, and tactile fruit grasping.
      </td>
    </tr>
    <tr>
      <td>
        📖 <b>Teleoperation:</b><br>
        <a href="https://github.com/BrainCoTech/Revo-Retargeting/tree/revo3_retargeting">Revo3 + MANUS Glove</a><br>
        <a href="https://github.com/BrainCoTech/Revo-Retargeting/tree/revo2_retargeting">Revo2 + MANUS / Hex Glove</a><br>
        ROS 2 Humble teleoperation workspaces; select the branch for your hardware.<br>
        <a href="https://www.brainco-hz.com/docs/revolimb-hand/ecology/arm.html">Revo Hand + EMG Armband</a><br>
        <a href="https://www.brainco-hz.com/docs/revolimb-hand/ecology/glove_brainco.html">Revo Hand + BrainCo Glove</a><br>
        <a href="https://www.brainco-hz.com/docs/revolimb-hand/ecology/glove_manus.html">Revo Hand + Manus Glove</a><br>
        Teleoperation via EMG armband, motion capture glove, or Manus data glove.
      </td>
    </tr>
  </tbody>
</table>

---

## 🧠 Neural Interface — Open Source Projects

> 🔒 Repositories marked with a lock are private. Please [contact us](mailto:pr@brainco.cn) for access.

<table>
  <thead>
    <tr>
      <th>Category</th>
      <th>Project</th>
    </tr>
  </thead>
  <tbody>
    <!-- ===== EEG & Stimulation ===== -->
    <tr>
      <td colspan="1" rowspan="3" align="center">
        <b>EEG & Stimulation</b>
      </td>
      <td>
        🔒 <a href="https://github.com/BrainCoTech/eeg-32ch-example">32ch EEG SDK</a><br>
        Examples for the 32-channel EEG system.
      </td>
    </tr>
    <tr>
      <td>
        🔒 <a href="https://github.com/BrainCoTech/brainsync-sdk-example">BrainSync SDK</a><br>
        Examples for BrainSync — concurrent 8-channel EEG acquisition and 2-channel electrical stimulation (CES / tCES).
      </td>
    </tr>
    <tr>
      <td>
        🔒 <a href="https://github.com/BrainCoTech/bc-trb-example">TriggerHub SDK</a><br>
        Examples for TriggerHub event marker system.
      </td>
    </tr>
    <!-- ===== Sleep Monitoring ===== -->
    <tr>
      <td align="center">
        <b>Sleep Monitoring</b>
      </td>
      <td>
        🔒 <a href="https://github.com/BrainCoTech/morpheus-sdk-example">Morpheus SDK</a><br>
        Examples for Morpheus / Melody sleep monitoring devices.
      </td>
    </tr>
    <!-- ===== BCI Headbands ===== -->
    <tr>
      <td colspan="1" rowspan="3" align="center">
        <b>BCI Headbands</b>
      </td>
      <td>
        🔒 <a href="https://github.com/BrainCoTech/oxyzen-sdk-example">OxyZen SDK</a><br>
        Examples for OxyZen headband.
      </td>
    </tr>
    <tr>
      <td>
        🔒 <a href="https://github.com/BrainCoTech/crimson-sdk-example">Crimson SDK</a><br>
        Examples for Crimson metal electrode headband.
      </td>
    </tr>
    <tr>
      <td>
        🔒 <a href="https://github.com/BrainCoTech/clear-sdk">Clear SDK</a><br>
        Examples for Clear soft headband.
      </td>
    </tr>
    <!-- ===== Education ===== -->
    <tr>
      <td align="center">
        <b>Education</b>
      </td>
      <td>
        <a href="https://github.com/BrainCoTech/brain_arduino">BrainAI Arduino Library</a><br>
        Arduino library for BrainAI educational programming platform.
      </td>
    </tr>
  </tbody>
</table>

---

## 🤝 Support & Contact

Need help with our SDKs, firmware, or hardware products? Reach out through the following channels:

- 📋 **Technical Support:** [Submit a Ticket](https://web.static.brainco.cn/work-order)
- 📧 **General Inquiries:** [pr@brainco.cn](mailto:pr@brainco.cn)

---

## License

Each repository contains its own license. Please check the `LICENSE` file in each project.
