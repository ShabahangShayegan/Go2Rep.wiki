Welcome to the Go2Rep wiki: 

This document provides a comprehensive guide to the Go2Rep graphical user interface (GUI). It covers installation procedures, potential issues during setup, and a detailed breakdown of each GUI section. For each module, we explain its input/output behavior, limitations, known bugs, and, where applicable, alternative methods for performing the same functions.

Here We start with the known prerequisites of the program 
## Prerequisites

Before using **Go2Rep**, ensure that the following requirements are met.  
Some dependencies are provided, but others may depend on your specific system configuration.  
If you encounter setup issues, bugs, or missing steps, please reach out for assistance.

---

### 1. QR Barcode Scanning using GoPros



✅ Ensure you can scan QR codes on your GoPro cameras **before** running the pipeline. In the other word install gopro labs firmware (https://gopro.github.io/labs/)

**GoPro Labs QR Codes** are used for:

**Help Popup Contents:**

- **Precision Time Control**  
  Opens GoPro Labs' documentation for synchronizing camera time precisely.  
  🔗 (https://gopro.github.io/labs/control/precisiontime/)

- **Settings Control**  
  Provides access to QR-based camera settings customization.  
  🔗 (https://gopro.github.io/labs/control/settings/)

---- **Mocap Barcode**  
  Show a motion capture QR code string. Here is an example for 1080p and 30FPS
```
mVr10p30fNcNe0L2w40i8M8sMe0fL0
```

- **Filename Convention QR Code**  
Directs users to the QR code generator for filename formatting.  
🔗 (https://gopro.github.io/labs/control/basename/)

- **Naming Convention **  
Example environment variable to define file naming:  
```
oMBASE="[yyyymmdd_HHMMSS]-CAMERA02-"
```

-Filename Convention QR Code:
Directs users to the QR code generator for filename formatting. 🔗 [Link](https://gopro.github.io/labs/control/basename/)


---
### 2. PC Wi-Fi Setup

For COHN WiFi connection Some system operations require **Wi-Fi scanning capability**:

- **Windows:** Wi-Fi scanning with `netsh` requires location services to be enabled:
  1. Open **Settings**
  2. Go to **Privacy & security → Location**
  3. Enable **Location services**
  4. Enable **Allow apps to access your location**
  5. Restart the application

---

### 3. Anaconda Installation

Anaconda (or Miniconda) is required to set up the Python environment for Go2Rep.  

📄 Installation instructions: [Anaconda Documentation](https://docs.anaconda.com/free/anaconda/install/)  

Once installed, create the environment using the provided instructions in in the Go2Rep main page:

```bash
conda activate go2rep
```

### 3. Dependencies

The Anaconda-compatible Python environment, available for download from the repository’s main page, includes all required dependencies.
- **Note:** There might be additional requirements depending on your workflow and hardware configuration that are not listed yet.

---

### 4. CUDA (for Manual Synchroniser)


The **Manual Synchronisation** module uses **CUDA acceleration** for:

- Real-time frame color inversion
- Smooth GUI rendering

Ensure that:

- You have a compatible **NVIDIA GPU**
- The correct **CUDA Toolkit** and drivers are installed

If you don't want to use this module you can deactivate this button by deleting everythhing which is defined in the following function 
```
def on_manual_sync(self):
```
Also don't import the manual sync function from Go2Rep.tools

---
### 5.English Windows (for GoPro Preview button)
The GUI itself doesn't require english windows.
GoPro Preview function only works on english windows.




