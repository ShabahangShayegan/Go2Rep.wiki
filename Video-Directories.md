## 2. Video Storage Directory + Theia Classified Directory

### Video Storage Directory
This setting defines the **destination folder** where collected GoPro videos will be stored.  
You can:
- Paste the directory path directly into the input field.
- Use the **Browse** button to navigate and select the folder.

This directory acts as the **root location** for all subsequent processing tasks, including:
- Video downloading (mono or multi-cam)
- Synchronization
- Calibration
- Theia classification

#### Video Collection Methods
Videos can be added to this directory using several methods:
- **AP Wi-Fi Transfer** – Compatible with GoPro HERO11 and HERO13.
- **COHN Wi-Fi Transfer** – Primarily used with GoPro HERO13.
- **Manual Transfer** – Copy videos directly from the SD card to the designated directory.

⚠ **Important:** Ensure this directory is properly set before starting any operations to avoid errors in later stages.

**Pre-requisite for:**
- `on_collect_videos()`
- `on_collect_videos_mono()`
- `on_manual_sync()`
- `on_timecode_sync()`
- `on_theia_classify()`
- `on_calib_scene()`

---

### Theia Classified Directory
This setting defines the **output folder** where Theia-classified and processed videos will be saved.  
You can:
- Select the folder using the **Browse** button.
- View the chosen path in the provided text field.

This path is critical for all operations that generate output, including:
- Manual and timecode synchronization
- Theia classification
- Calibration scenes

⚠ **If this directory is not set**, these features will prompt a warning and cannot proceed.

**Pre-requisite for:**
- `on_manual_sync()`
- `on_timecode_sync()`
- `on_theia_classify()`
- `on_calib_scene()`

---

### Dependency Between Directories
Each of the above functions checks **both** the Video Storage Directory and Theia Classified Directory before executing, and logs relevant information or errors.
