# 🌐 IDS 6742: Real-Time Simulation Modeling for Digital Twins

Welcome to the official GitHub Organization for **IDS 6742**, a graduate-level course offered by the School of Modeling, Simulation, and Training (SMST) at the University of Central Florida (UCF).

This organization serves as the central code repository and technical hub for the course. Here, you will find starter code, lab solutions, architectural examples, and resources required to build, connect, and deploy real-time Digital Twins.

---

## 🎯 About the Course

The era of static simulation modeling is evolving. This course equips students with the skills necessary to bridge the gap between physical assets and virtual environments. We move beyond traditional offline analysis to engineer **Digital Twins**—dynamic, living models that ingest real-time IoT data, predict future states, and send actionable optimization commands back to the physical world.

**Core Technologies Explored:**
*   **Simulation Engine:** AnyLogic (Multi-Paradigm Modeling: DES, ABM, SD)
*   **Connectivity & Pipelines:** Python, MQTT (Publish/Subscribe), OPC UA
*   **Data Storage:** Time-Series Databases (InfluxDB)
*   **Analytics:** Simulation-Based Optimization, State Reconstruction

---

## 📂 Repository Structure

This organization contains several repositories corresponding to different phases of the course. *Note: Some repositories will become visible as the semester progresses.*

*   [`/lab-materials`](#) - Starter files, datasets, and AnyLogic `.alp` templates required for weekly lab assignments.
*   [`/python-edge-scripts`](#) - Python scripts utilizing libraries like `paho-mqtt` to simulate physical sensors and edge devices.
*   [`/digital-twin-architectures`](#) - Example code demonstrating end-to-end data pipelines (Sensor $\rightarrow$ Broker $\rightarrow$ Database $\rightarrow$ Twin).
*   [`/capstone-templates`](#) - Guidelines and structural templates for the final Digital Twin project.

---

## 🚀 Getting Started

If you are a student currently enrolled in IDS 6742:

1.  **Clone or Download:** You can clone individual repositories using Git, or download the ZIP files directly to your local machine.
2.  **Environment Setup:** Ensure you have the required software installed:
    *   [AnyLogic Personal Learning Edition (PLE)](https://www.anylogic.com/downloads/personal-learning-edition/)
    *   [Python 3.x](https://www.python.org/downloads/)
3.  **Dependencies:** When working with Python scripts, refer to the `requirements.txt` file in the specific repository to install necessary packages (e.g., `pip install -r requirements.txt`).

---

## 📚 Essential Resources

*   **Course Textbook:**[Real-Time Simulation Modeling for Digital Twins](https://bulentsoykan.github.io/real-time-simulation-book/)
*   **Course LMS:** [Webcourses@UCF](https://webcourses.ucf.edu/) (For syllabus, grades, and lecture slides)
*   **Instructor:** Dr. Bulent Soykan ([www.bulentsoykan.com](http://www.bulentsoykan.com))

---

## ⚠️ Academic Integrity

The code provided in these repositories is intended for educational purposes and to serve as a foundation for your own work. Please refer to the course syllabus regarding the Academic Integrity policy and the authorized use of Generative AI tools. All final submissions must reflect your own engineering and architectural design.
