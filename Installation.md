0. Installation
Installation via Anaconda
1.	Click on the installation link: [XXXX] (Replace this with your actual link.)
2.	Add Go2Rep to your Anaconda environment:
o	Navigate to:
C:\ProgramData\anaconda3\envs\
o	Locate your environment folder (e.g., Go2Rep).
o	Ensure that Go2Rep is properly placed in:
C:\ProgramData\anaconda3\envs\Go2Rep\Lib\site-packages\Go2Rep
3.	Launch the GUI:
o	Open the terminal or Anaconda Prompt.
o	Navigate to the folder:
cd C:\ProgramData\anaconda3\envs\Go2Rep\Lib\site-packages\Go2Rep
o	Activate Go2Rep environment :
conda activate Go2Rep
o	Run the following command:
python main_gui.py
Download the Example Project
If you want, you can download the Go2Rep example by clicking on this link (replace XXX with your actual download link): Download link: XXX
After downloading, extract and place the contents into the following directory:
C:\ProgramData\anaconda3\envs\Go2Rep\Lib\site-packages\Go2Rep\Example_Go2Rep
Troubleshooting of anaconda installation
Problem 1
'python' is not recognized as an internal or external command
Cause:
Python is either not installed or its path is not added to the system’s PATH variable.
Solution:
Step 1: Check if Python is installed
Open CMD and type:
python --version
If you get a message saying 'python' is not recognized, continue to the next step.
Step 2: Install Python
Download Python from: https://www.python.org/downloads/
During installation, make sure to check the box that says:
Add Python to PATH before clicking Install Now.
Step 3: Add Python to PATH manually (if needed)
1.	Open:
Control Panel > System > Advanced system settings > Environment Variables
2.	Under System variables, select Path and click Edit.
3.	Click New and add the path to Python (e.g., C:\ProgramData\anaconda3 or wherever your python.exe is located).
Step 4: Restart CMD and check again
Type:
python --version
