## Installing a Pre-Build Image on a Raspberry Pi
Modifying a fresh raspberry pi to work with the `sweep-3d-scanner` code can be a lengthy process. Additionally, the `sweep-3d-scanner` code and its dependencies will evolve and improve rapidly. You can always ssh into the pi and update the scanner code to the latest revision, but this can be cumbersome. 

As an alternative, we provide pre-built downloadable raspbian images. These images include all of the modifications to the pi, pre-installed dependencies, pre-installed scanner code etc. All you have to do is flash the image to an SD card and you can be up and running with a functional scanner. 

1. Remove the SD card from the raspberry pi. Be sure to properly shutdown before hand using `sudo halt` or `sudo shutdown -h now` 
2. Download the latest pre-built image from [here](coming soon).
3. Download [Etcher](https://etcher.io/).
4. Insert the SD card into your computer. You'll likely need an adapter.
5. Open Etcher
6. Select the downloaded image
7. Select the inserted SD card
8. Hit `Flash`
9. When Etcher is finished flashing the SD card, eject and remove the SD card. Then insert it into the raspberry pi.

**Note:** While the pre-built images allow one to create a functional-scanner with limited setup, the project is still in development. There are a few dependencies and codebases that all come together to produce a working application. After flashing an image, we suggest you connect (ssh) to the pi and peruse the contents. The more you understand the processes involved, the easier it will be to troubleshoot issues and create lasting solutions.