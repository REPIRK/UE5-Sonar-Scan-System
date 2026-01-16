# 📡 UE5 Advanced Sonar Scan System

**A post-process based visual scanning mechanic designed for horror and sci-fi games.**
This project demonstrates Technical Art skills, specifically in Shader Math (HLSL logic via Nodes) and Blueprint Actor Component architecture.

🎥 **[Watch Demo Video](https://youtu.be/IfisOMb2Jgg?si=3JPqphERzRC3lz4R)**

---

## 🧠 Logic Breakdown

### 1. Post-Process Material Shader
The core visual effect is achieved through a custom Post-Process Material.
*   **World Space Math:** Uses `Absolute World Position` to calculate the distance between the pixel and the "Ping Origin".
*   **Wave Generation:** Uses `Distance` combined with `SmoothStep` to create a sharp, hollow ring effect that expands over time.
*   **Depth Stencil:** Can be combined with Custom Depth to highlight specific interactive objects through walls.

<img width="1473" height="892" alt="Material" src="https://github.com/user-attachments/assets/32578306-cbf4-4028-b18b-8eadf11387b8" />


### 2. Blueprint Controller (`BPC_SonarSystem`)
An Actor Component that drives the shader parameters in real-time.
*   **Dynamic Parameters:** Creates a *Dynamic Material Instance* at runtime.
*   **Tick Update:** Updates the `Radius` scalar parameter every frame based on `WaveSpeed * DeltaTime`.
*   **Queue System:** Implements a queue logic to handle multiple sonar pings simultaneously without cutting off the previous wave.


<img width="1652" height="885" alt="bpc_sonar2" src="https://github.com/user-attachments/assets/6e40d03d-ec37-492d-8cc9-6cc4534278e6" />
<img width="1919" height="895" alt="bpc_sonar" src="https://github.com/user-attachments/assets/22788fab-2713-4c8f-a0ed-9a8992c234b1" />

---

## 🛠️ Tech Stack
*   **Engine:** Unreal Engine 5
*   **Core:** Post-Process Materials, Material Instances
*   **Logic:** Blueprints (Actor Components)
*   **Math:** Vector Math, Linear Interpolation

---

*Note: This repository serves as a technical breakdown of the system logic. Full project files are not included.*
