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

---

### Restarting/Shutting down the Raspberry Pi
You should avoid unplugging the Raspberry Pi from power, until it has shutdown properly. Failing to shutdown the Raspberry Pi before pulling power could result in a corrupted SD card, requiring a re-flash. 

The scanner web application makes it easy to shutdown the pi. Simply navigate to the home page at [http://172.24.1.1:8080](http://172.24.1.1:8080) and hit the red button that says "Shutdown Raspberry Pi". Once the led on the pi has stopped blinking and turned a solid red, you can disconnect the pi from the battery.

Similarly, the scanner web application provides an easy button to restart the pi. This can be useful when you encounter an error or a failed scan that seems to have upset the system.

---

### Performing a scan

---

### Managing scan files

---

### Other