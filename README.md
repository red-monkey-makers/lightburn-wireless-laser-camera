<p align="center">
  <img src="assets/wifi-camera-logo.png" width="150" alt="Camera lens with a Wi-Fi signal">
</p>

# Build a Wi-Fi Camera for LightBurn

Turn a USB camera into a local-network video feed with a **Raspberry Pi Zero 2 W**. Test the feed in a browser, then add it to **LightBurn 2.2** and align it for an overhead or head-mounted workspace overlay.

- [What to buy](#what-to-buy)
- [Connect and stream the camera](#connect-and-stream-the-camera)
- [Start the stream automatically](#start-the-stream-automatically)
- [Add the network camera in LightBurn 2.2](#add-the-network-camera-in-lightburn-22)
- [Align and verify the overlay](#align-and-verify-the-overlay)
- [Troubleshoot the setup](#troubleshoot-the-setup)

## What to buy

| Item | What to look for |
| --- | --- |
| Raspberry Pi Zero 2 W | The model with 2.4 GHz Wi-Fi and a micro-USB OTG data port. A Pico or RP2350 development board cannot run this Raspberry Pi OS setup. |
| USB camera | Look for USB Video Class (UVC) compatibility and MJPEG output. Choose a wide-angle camera for overhead coverage or a compact close-focus camera for a head mount. |
| Micro-USB OTG adapter | Micro-USB male to USB-A female with USB host support, for a camera with a USB-A plug. |
| Micro-USB power supply | Regulated 5 V, 2.5 A. The official Raspberry Pi micro-USB supply is one option. |
| microSD card and reader | A 16 or 32 GB card is a practical choice. Use a card reader that fits your computer. |
| Mount and cable support | A rigid bracket and cable strain relief. A Pi case is optional. Check travel and clearance if the camera moves with the head. |

**Check focus and coverage before buying.** Measure from the planned lens position to the workpiece. An overhead camera should see the intended work area from that position. A close-focus borescope can work well on the head when the lens is sharp at the intended distance.

One example is the 3.9 mm USB borescope sold as Amazon item **B0DP2J6VDQ**. Its listing specifies a 4–10 cm focus range. Verify the image at your working distance and check the capture formats on the camera you receive. [Raspberry Pi Zero 2 W](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/) · [Example USB borescope](https://www.amazon.com/dp/B0DP2J6VDQ)

## Connect and stream the camera

1. **Prepare the microSD card.** In Raspberry Pi Imager, select **Raspberry Pi Zero 2 W** and **Raspberry Pi OS Lite (64-bit)**. In customization, use `laser-camera` as the hostname, create a user, enter your 2.4 GHz Wi-Fi details, and enable SSH. Writing the image erases the selected card.
2. **Connect the hardware.** With the Pi unplugged, insert the card. Connect the camera through the OTG adapter to the port labeled **USB**. Connect the power supply to **PWR IN** and give the Pi a couple of minutes to start.
3. **Connect over SSH.** Open Terminal or PowerShell on your computer and replace `YOUR_USERNAME` with the user you created. If `laser-camera.local` does not resolve, find the Pi’s IP address in your router’s client list and substitute it.

   ```bash
   ssh YOUR_USERNAME@laser-camera.local
   ```

4. **Find the camera and supported modes.** Run the commands below on the Pi. If the USB camera has a different capture device, substitute it for `/dev/video0`.

   ```bash
   sudo apt update
   sudo apt install -y v4l-utils ustreamer
   v4l2-ctl --list-devices
   v4l2-ctl -d /dev/video0 --list-formats-ext
   ```

5. **Start µStreamer.** This example uses the `MJPG` camera mode at 1280×720 and 25 fps. Substitute a resolution and frame rate your camera lists. For a YUYV-only camera, use `--format=YUYV` and start at a supported lower resolution.

   ```bash
   ustreamer --device=/dev/video0 --format=MJPEG \
     --resolution=1280x720 --desired-fps=25 \
     --host=0.0.0.0 --port=8080
   ```

6. **Verify live video.** Keep the SSH session open. On the computer that will run LightBurn, open `http://laser-camera.local:8080/stream` and move an object in front of the lens. Verify that the image updates continuously. The `/snapshot` endpoint displays a single frame.

[Raspberry Pi Imager and SSH setup](https://www.raspberrypi.com/documentation/computers/getting-started.html) · [µStreamer documentation](https://github.com/pikvm/ustreamer)

## Start the stream automatically

Once the browser test succeeds, press **Ctrl+C** in the Pi’s SSH terminal to stop the test stream. Create a systemd service so the stream starts whenever the Pi boots.

1. Open the service file.

   ```bash
   sudo nano /etc/systemd/system/laser-camera.service
   ```

2. Paste the configuration below. Use the same capture device, format, resolution, and frame rate that worked in your test. In Nano, save with **Ctrl+O**, press **Enter**, then exit with **Ctrl+X**.

   ```ini
   [Unit]
   Description=Laser camera stream
   After=network.target

   [Service]
   Type=simple
   DynamicUser=yes
   SupplementaryGroups=video
   ExecStart=/usr/bin/ustreamer --device=/dev/video0 --format=MJPEG \
     --resolution=1280x720 --desired-fps=25 \
     --host=0.0.0.0 --port=8080
   Restart=on-failure
   RestartSec=3

   [Install]
   WantedBy=multi-user.target
   ```

3. Enable and start the service. Check for `active (running)`, then open the live feed again. After a planned reboot, check the feed to verify it starts on its own.

   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now laser-camera.service
   systemctl --no-pager status laser-camera.service
   ```

**Keep the address stable.** Set a DHCP reservation in your router so the Pi keeps the same IP. If the computer and Pi are on separate networks, verify that the computer can reach TCP port 8080 on the Pi. The example serves an unauthenticated HTTP feed. Keep it on a trusted local network and leave internet port forwarding disabled for this service.

## Add the network camera in LightBurn 2.2

Start with a direct video URL you’ve tested in a browser on the LightBurn computer. For an existing IP camera, use its direct feed URL in place of the Pi’s `/stream` URL.

1. In LightBurn, open **Window → Cameras / Overlays** and click **Add Camera**. You can also use **Laser Tools → Manage Cameras → Add New**.
2. Select **Network** and enter the video address in **Network URL**. Replace the example IP below with the Pi’s address, or use the hostname if it resolves.

   | Field | Example |
   | --- | --- |
   | Camera type | Network |
   | Network URL | `http://192.168.1.50:8080/stream` |
   | Framerate | Start at 15 fps in LightBurn. Increase if the preview is responsive. |

3. Click **Connect** and move an object in front of the camera to confirm the preview updates.
4. Choose **Create New Lens Calibration** for a new USB camera. Use LightBurn’s AprilTag pattern. Keep the camera steady and the pattern flat, well lit, and in focus. Follow the wizard as it asks for views in different parts of the frame.
5. For a close-focus borescope, print the pattern small enough to fit the narrow field of view at a distance where it is sharp. Keep the stream resolution and lens focus consistent as you move on to workspace alignment.

[Add a Camera in LightBurn 2.2](https://docs.lightburnsoftware.com/2.2/Reference/Cameras/AddACamera/) · [Lens calibration and AprilTag pattern](https://docs.lightburnsoftware.com/2.2/Reference/Cameras/Calibration/)

## Align and verify the overlay

Lens calibration corrects optical distortion. Workspace alignment maps the corrected image to the laser’s work area. Align with the camera in its final mount, using the intended capture resolution and working height.

### Head camera

1. Secure the camera to the head so it cannot shift. With the laser disabled, jog through the usable area and check that the bracket and cable clear the workpiece, lid, and gantry.
2. In **Cameras / Overlays**, click **Alignment** and choose **Head Camera**. Follow the wizard to size and engrave the alignment pattern on suitable scrap, then complete target alignment. Start with the automatic option if the targets are sharp and easy to detect.
3. Start with a **Single** capture to verify a small area. Use **Selected** or **Workspace** capture when you want LightBurn to stitch views from multiple head positions.

### Overhead camera

1. Mount the camera where it can see the intended work area. For a lid mount, return the lid to the same fully open position when capturing an overlay.
2. In **Cameras / Overlays**, click **Alignment** for that camera. Follow the wizard to size and engrave a pattern covering most of the intended area. Complete target alignment, then select **Update Overlay**.

### Placement check

Compare the overlay with known points on scrap, including near the edges. Frame or run a test job on scrap before relying on the overlay for placement. Redo alignment after moving the mount. If you change the camera, focus, or capture resolution, verify lens calibration before aligning again.

Follow the laser manufacturer’s operating instructions and stay with the machine while it runs. Keep the mount and cable clear of moving parts and the beam path.

[Head cameras](https://docs.lightburnsoftware.com/2.2/Reference/Cameras/HeadMountedCamera/) · [Workspace alignment](https://docs.lightburnsoftware.com/2.2/Reference/Cameras/Alignment/) · [Cameras and overlays](https://docs.lightburnsoftware.com/2.2/Reference/Cameras/CamerasWindow/)

## Troubleshoot the setup

| Symptom | What to check |
| --- | --- |
| Pi is unreachable | Check power and the router’s client list. Verify the network offers 2.4 GHz. Try the Pi’s IP address if its hostname does not resolve. |
| Camera is missing | Verify the OTG adapter and the USB data port. Reconnect the camera and run `v4l2-ctl --list-devices` again. If the Pi resets or the camera drops off, check the power supply and adapter. |
| Browser loads a menu | Add `/stream` for live video, `/snapshot` for a still image, or `/state` for server status. |
| Video freezes or looks corrupt | Move an object in front of the lens and reload `/snapshot`. If it changes, try another browser with a single stream open. If it stays frozen, restart with a lower supported MJPEG resolution such as 640×480 and check the cable and camera. If the image is still faulty, test the camera directly on a computer. |
| Browser works but LightBurn fails | Open the exact URL on the LightBurn computer. Use the direct `/stream` endpoint or try the Pi’s IP address. Close extra stream tabs and verify that LightBurn is set to **Network**. |
| Stream fails after reboot | Check the service log. If the capture device number changed, use a stable capture-device symlink from `/dev/v4l/by-id/` when available. Then run `sudo systemctl daemon-reload` and `sudo systemctl restart laser-camera.service`. |
| Overlay is shifted or blurry | Check lighting, focus at the working distance, camera rigidity, and material height. Rerun alignment if the mount moved. |

Read the last 50 entries in the service log on the Pi.

```bash
sudo journalctl -u laser-camera.service -n 50 --no-pager
```

[LightBurn camera troubleshooting](https://docs.lightburnsoftware.com/2.2/Troubleshooting/CameraTroubleshooting/) · [µStreamer project and usage](https://github.com/pikvm/ustreamer)
