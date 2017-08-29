Work in Progress...

---

### Connecting to the Raspberry Pi
1. Turn on the Raspberry Pi by connecting it to the battery.
2. Go to your computer/phone wifi settings and connect to the `Pi3-AP` network using password `raspberry`.

**Note:** If your Raspberry Pi is not connected to Ethernet, your wifi settings might show a warning that you are not connected to the internet. You do not need internet to use the scanner web application, as your computer is connected to the Raspberry Pi's hosted wifi access point. However, if you want to develop or modify the code, you'll want to connect the Raspberry Pi to Ethernet.

---

### Opening the Webapp in a browser
1. Once you've connected to `Pi3-AP`, open a web browser such as [google chrome](https://www.google.com/chrome/)
2. Navigate to [http://172.24.1.1:8080](http://172.24.1.1:8080) in the url field as you would a normal webpage
3. You should be presented with the home page of the scanner web application

![homepage](https://s3.amazonaws.com/scanse/3D-Scanner/docs/imgs/webapp/homepage_1_phone.PNG)
---

### Restarting/Shutting down the Raspberry Pi
You should avoid unplugging the Raspberry Pi from power, until it has shutdown properly. Failing to shutdown the Raspberry Pi before pulling power could result in a corrupted SD card, requiring a re-flash. 

The scanner web application makes it easy to shutdown the pi. Simply navigate to the home page at [http://172.24.1.1:8080](http://172.24.1.1:8080) and hit the red button that says "Shutdown Raspberry Pi". Once the led on the pi has stopped blinking and turned a solid red, you can disconnect the pi from the battery.

Similarly, the scanner web application provides an easy button to restart the pi. This can be useful when you encounter an error or a failed scan that seems to have upset the system.

---

### Performing a scan
**Note:** Make sure the MotorHAT is plugged into the battery, and that the sweep sensor is plugged into the Raspberry Pi.
1. From the homepage, press the "Perform Scan" Button
2. From the Scan Page, enter a name for the file and select the desired scan settings. The following scan settings are recommended for a good balance of performance and speed.
3. Press the "Start Scan" Button to begin the scan.

![scan settings](https://s3.amazonaws.com/scanse/3D-Scanner/docs/imgs/webapp/scan_progress_1_phone.PNG)



The scan process involves a few stages. The status of the scan will be conveyed in the GUI. You should see the following sequence:

- Resetting device (~11 seconds)
- Adjusting device settings (~2 seconds)
- Waiting for calibration routine and motor speed to stabilize (~8 seconds)
- Resetting base to home position (~10-30 seconds depending on the starting position)
- Initiating scan... (~2 seconds)
- Scan in Progress... (duration of scan)
- Scan Complete!

Setup | Progress | Finished
:-------------------------:|:-------------------------:|:-------------------------:
![scan progress 1](https://s3.amazonaws.com/scanse/3D-Scanner/docs/imgs/webapp/scan_progress_2_phone.PNG)  | ![scan progress 2](https://s3.amazonaws.com/scanse/3D-Scanner/docs/imgs/webapp/scan_progress_3_phone.PNG)  |  ![scan progress 3](https://s3.amazonaws.com/scanse/3D-Scanner/docs/imgs/webapp/scan_progress_4_phone.PNG)

**Note:** The application might error in various places (underlying SDK, python bindings, python scanner script, node script etc.). Some of these errors are properly detected, and reported to the user via an error message on the front-end. However, in the early stages of development, occasionally an error slips through undetected and causes the script to hang. If the UI hasn't changed in a relatively long period of time, then it is likely some error occurred. If this is the case, the webapp should still receive routing requests. Simply navigate back to the homepage and reboot the Pi with the "Restart" button. Then connect to the `Pi3-AP` access point and try again.

---

### Managing scan files
Once you've performed a scan, you can download or delete the file from the `File Manager`, which is accessible from the button on the home page. 

- Use the dropdown to select a scan file.
- Press the blue download button to download the scan file to your computer or phone. 
- Press the red delete button to delete the scan file from the Raspberry Pi.

![file manager](https://s3.amazonaws.com/scanse/3D-Scanner/docs/imgs/webapp/file_manager_1_phone.PNG
)

**Note:** The scanner only stores files in `.csv` format. If you select an alternate download format, the RaspberryPi has to convert the file to the new format before serving it. This can take a while depending on the file size (a medium density scan can take 5-10 seconds, while a high res scan can take almost 30 seconds to convert). You can always convert the `.csv` files from the SweepVisualizer desktop application as well.

---

### Viewing scan files
**Default File Format:**

Try opening a scan file in excel or any text editor. The format is incredibly simple.
- `SCAN_INDEX`: the index of the 2D scan to which this point belongs. See more info in the Theory of Operation section [here](https://github.com/scanse/sweep-3d-scanner/wiki/Scanner-Scripts).
- `X`: the x coordinate of the 3d point
- `Y`: the y coordinate of the 3d point
- `Z`: the z coordinate of the 3d point
- `SIGNAL_STRENGTH`: the signal strength of point (range 0:255)

Example:
```csv
SCAN_INDEX,X,Y,Z,SIGNAL_STRENGTH
0,-1,-89,498,183
0,-1,-84,493,191
0,-1,-79,495,191
....
```

It should be easy to integrate these scan files into your own software or pipeline. It wouldn't take much to parse the file in most major 3D software programs.

**Viewing:**

The [Sweep Visualizer](https://support.scanse.io/hc/en-us/sections/207173067-Sweep-Visualizer) can open these CSV point cloud files directly, and provides a lot of useful features, including:
- viewing multiple 3D scan files
- transforming 3D scan files
- merging transformed 3D scan files
- exporting merged results

For more information regarding these tools, see the article: [Intro to the Map Tab](https://support.scanse.io/hc/en-us/articles/115005980407-Intro-to-the-Map-Tab).

For an alternative viewing option (first person + Virtual Reality), checkout the [Unity Viewer project](https://github.com/scanse/sweep-3d-scanner-unity-viewer).

**Converting:**

If you require a file format that is not provided by the scanner, you can try opening the `.xyz` or `.ply` file formats in freely available programs such as meshlab or cloudcompare. From those programs you can export in a variety of other file formats which may be compatible with your software of choice.
