# Main Application Window Layout

The Go2Rep GUI consists of three main sections:

- **Left Panel:**  
  Contains controls for selecting directories and discovering connected GoPro devices.

- **Center Panel:**  
  Displays the live preview stream from the GoPro camera.

- **Right Panel:**  
  Includes options for GoPro model selection, tool settings, and video processing features.

---

## Known Issues & Improvements

- The application window can be resized to fit various screen resolutions, but dynamic scaling improvements are planned for better adaptability across devices.

- Some GUI elements appear in popup sub-windows when a module is activated. These may not always scale perfectly depending on screen settings.

---

## Troubleshooting

If the GUI does not display correctly (e.g., elements appear too large or small, or some controls are missing), try the following:

### Adjust System Display Settings

Navigate to:

```
Windows Settings → Display → Resolution

```


Try different screen resolutions to see if that resolves the issue.

### Modify Interface Size in Code

You can manually adjust the default window size in the code. Locate the following section in the `GoProControllerGUI` class and change the geometry as needed:

```python
class GoProControllerGUI:
    def __init__(self, root, loop):
        self.root = root
        self.loop = loop
        self.root.title("Go2Rep")
        # Uncomment and edit the line below to change the default window size
        # self.root.geometry("2500x1200")
```
If you want, I can help you add screenshots or tips on how to customize the GUI further!
<img src="https://github.com/ShabahangShayegan/Go2Rep/blob/main/Assets/Image1.png" alt="Go2Rep GUI" width="1000" />
