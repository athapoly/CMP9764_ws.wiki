# Getting Started

Welcome to the **CMP9764** module. This guide will walk you through setting up your development environment. We use a containerized approach to ensure that everyone has a consistent experience regardless of their base operating system.

---

## 1. Install Docker Desktop
We use **Docker** to provide a pre-configured ROS 2 with MoveIt2 and Gazebo environment. This prevents installation conflicts and ensures all dependencies are met.

* **Download:** Only in our own machine. Docker is already installed at lab PCs. Get [Docker Desktop](https://docs.docker.com/desktop/) for Windows, Mac, or Linux.
* **Setup:** Follow the installation wizard. 
* **Verify:** Open a terminal and type `docker --version`. If it returns a version number, you are good to go.

## 2. Install VS Code
If you are working on your own machine (and not in the university lab), you will need **Visual Studio Code**.

* **Download:** [code.visualstudio.com](https://code.visualstudio.com/)
* **Extensions:** To bridge your local machine with the Docker container, you **must** install the **Dev Containers** extension from the VS Code Marketplace and the Github extension as well

## 3. Clone the Workspace
Once your tools are installed, you need to download the source code for this module.

1.  Open your terminal or command prompt.
2.  Navigate to your preferred working directory.
3.  Clone the repository:
    ```bash
    git clone [https://github.com/athapoly/CMP9764_ws.git](https://github.com/athapoly/CMP9764_ws.git)
    ```
4.  **Follow the Repo Instructions:** Navigate to the [CMP9764_ws Repository](https://github.com/athapoly/CMP9764_ws) and follow the specific steps in the `README.md` to build and launch the container.

---

## 4. Verify Your Setup (MoveIt 2 Demo)
To ensure that your graphics forwarding and ROS 2 environment are functioning correctly, we will run the MoveIt 2 tutorial demo. MoveIt 2 is the industry standard for robotic motion planning and manipulation.



### Steps to Run the Test:
1.  Open your workspace in **VS Code**.
2.  Reopen the folder in the **Dev Container** (click the green icon in the bottom-left corner).
3.  In the integrated terminal, source the ROS Humble environment:
    ```bash
    source /opt/ros/humble/setup.bash
    ```
4.  Launch the Panda robot move group demo:
    ```bash
    ros2 launch moveit_resources_panda_moveit_config demo.launch.py
    ```

**Success Criteria:**
* An **RViz** window should open showing a Franka Panda robot arm.
* You should be able to interact with the robot's end-effector (the interactive marker).
* Clicking **"Plan and Execute"** in the Motion Planning tab should animate the robot.

---
**Next Step:** Once your setup is verified, you can proceed to ****.