# 0. Installation

## Installation via Anaconda

1. Click on the installation link to download the anaconda environment : ([Link1](https://drive.google.com/file/d/1sXM7SYr03VyQOskW2x5Of3cj5IBftGFn/view?usp=sharing))

2. Add Go2Rep to your Anaconda environment:
   - Navigate to:  
     `C:\ProgramData\anaconda3\envs\`
   - Locate your environment folder (e.g., `Go2Rep`).
   - Ensure that Go2Rep is properly placed in:  
     `C:\ProgramData\anaconda3\envs\Go2Rep\Lib\site-packages\Go2Rep`

3. Launch the GUI:
   - Open the terminal or Anaconda Prompt.
   - Navigate to the folder:  
     ```bash
     cd C:\ProgramData\anaconda3\envs\Go2Rep\Lib\site-packages\Go2Rep
     ```
   - Activate Go2Rep environment:  
     ```bash
     conda activate Go2Rep
     ```
   - Run the following command:  
     ```bash
     python main_gui.py
     ```

## Download the Example Project

If you want, you can download the Go2Rep example by clicking on this link:  
[Link1](https://drive.google.com/file/d/1Wv62sN7fTf5F5CKy3CZ9Czl1zty_tcOg/view?usp=sharing)

After downloading, extract and place the contents into the following directory:  
`C:\ProgramData\anaconda3\envs\Go2Rep\Lib\site-packages\Go2Rep\Example_Go2Rep`

---

## Troubleshooting of Anaconda Installation

### Problem 1  
**'python' is not recognized as an internal or external command**

**Cause:**  
Python is either not installed or its path is not added to the system’s PATH variable.

**Solution:**

**Step 1: Check if Python is installed**  
Open CMD and type:  
```bash
python --version
```
If you get `'python' is not recognized`, proceed to the next step.

2. **Install Python**  
Download Python from [https://www.python.org/downloads/](https://www.python.org/downloads/)  
During installation, **make sure to check the box:**  
> Add Python to PATH  
before clicking **Install Now**.

3. **Add Python to PATH manually (if needed)**  
- Open:  
  `Control Panel > System > Advanced system settings > Environment Variables`  
- Under **System variables**, select **Path** and click **Edit**.  
- Click **New** and add the folder path where `python.exe` is installed, for example:  
  ```
  C:\ProgramData\anaconda3
  python --version
  ```
4. **Restart Command Prompt and verify**  
- Run:    
  `Control Panel > System > Advanced system settings > Environment Variables`  
- Under **System variables**, select **Path** and click **Edit**.  
- Click **New** and add the folder path where `python.exe` is installed, for example:  
  ```
  C:\ProgramData\anaconda3
  python --version
  ```
### Problem 2: 
**`nvcc compilation failed / Cannot find compiler 'cl.exe' in PATH`**

**Cause:**  
CUDA’s `nvcc` compiler needs the Microsoft C++ compiler (`cl.exe`), which isn’t found in your system PATH.

**Solution:**

1. **Install Visual Studio with C++ Build Tools**  
Download Visual Studio from [https://visualstudio.microsoft.com/](https://visualstudio.microsoft.com/)  
During installation, select the workload:  
> Desktop development with C++

2. **Activate Visual Studio environment variables**  
Open a command prompt and activate your conda environment:
 ```
conda activate Go2Rep
cd C:\ProgramData\anaconda3\envs\Go2Rep\Lib\site-packages\Go2Rep
 ```
Then run the Visual Studio environment setup script: 
 ```
"C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvars64.bat"
 ```
This configures environment variables so `cl.exe` can be found.

3. **Run your GUI script**
     ```bash
     python main_gui.py
     ```