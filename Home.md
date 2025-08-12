Welcome to the Go2Rep wiki: 

This document provides a comprehensive guide to the Go2Rep graphical user interface (GUI). It covers installation procedures, potential issues during setup, and a detailed breakdown of each GUI section. For each module, we explain its input/output behavior, limitations, known bugs, and, where applicable, alternative methods for performing the same functions.

Here We start with the known prerequisites of the program 
## Prerequisites

Before using **Go2Rep**, ensure that the following requirements are met.  
Some dependencies are provided, but others may depend on your specific system configuration.  
If you encounter setup issues, bugs, or missing steps, please reach out for assistance.

---

### 1. Barcode Scanning & GoPro Wi-Fi Setup

**GoPro Labs QR Codes** are used for:

**Help Popup Contents:**

- **Precision Time Control**  
  Opens GoPro Labs' documentation for synchronizing camera time precisely.  
  🔗 [View Documentation](https://gopro.github.io/labs/control/precisiontime/)

- **Settings Control**  
  Provides access to QR-based camera settings customization.  
  🔗 [View Documentation](https://gopro.github.io/labs/control/settings/)

- **Mocap Barcode**  
  Displays a motion capture barcode string
```
mVr10p30fNcNe0L2w40i8M8sMe0fL0
```

- **Filename Convention QR Code**  
Directs users to the QR code generator for filename formatting.  
🔗 [View Documentation](https://gopro.github.io/labs/control/basename/)

- **Naming Convention Sample**  
Example environment variable to define file naming:  
```bash
oMBASE="[yyyymmdd_HHMMSS]-CAMERA02-"
```

-Filename Convention QR Code:
Directs users to the QR code generator for filename formatting. 🔗 [Link](https://gopro.github.io/labs/control/basename/)

Naming Convention Sample:
Shows an example environment variable to define file naming:
oMBASE="[yyyymmdd_HHMMSS]-CAMERA02-"

✅ Ensure you can scan QR codes on your GoPro cameras **before** running the pipeline.  

### 2. PC Wi-Fi Setup
✅ Make sure **Wi-Fi access point (AP) mode** is enabled on your GoPro devices.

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

Once installed, create the environment using the provided `environment.yml` file:

```bash
conda env create -f environment.yml
conda activate go2rep
```