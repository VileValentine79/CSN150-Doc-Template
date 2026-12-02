# Cybersecurity : CSN150
Project: ESP32 Access Point

# ESP32-CAM Access Point Web Server

## Overview
This project configures an **AI Thinker ESP32-CAM** module as a standalone Wi-Fi Access Point (`SoftAP`) that hosts a live video streaming web server without requiring an external Wi-Fi router. Once connected to the ESP32-CAM's wireless network, any client device can access the camera interface and stream live video at `http://192.168.4.1`.

## Hardware & Software Used
* **Microcontroller:** AI Thinker ESP32-CAM (`CAMERA_MODEL_AI_THINKER` with PSRAM)
* **Connection / Port:** USB-to-Serial programmer on `COM3` (115200 baud)
* **IDE & Board Package:** Arduino IDE with the ESP32 board package (`AI Thinker ESP32-CAM` board selected)
* **Firmware Sketch:** `CameraWebServer_Access_Point.ino` (with `app_httpd.cpp`, `camera_index.h`, and `camera_pins.h`)

## Network Configuration
* **Wi-Fi Mode:** Access Point (`WiFi.softAP`)
* **SSID:** `ESP32-CAM`
* **Password:** `123456789`
* **Web Server URL:** `http://192.168.4.1`

## Setup & Execution Steps
1. **Extract Sketch Files:** Extracted the entire `CameraWebServer_Access_Point` archive into a standard folder so Arduino IDE could load all companion header and source files (`camera_pins.h`, `camera_index.h`, and `app_httpd.cpp`).
2. **Select Camera Model & Credentials:** Enabled `#define CAMERA_MODEL_AI_THINKER` and configured `ssid = "ESP32-CAM"` and `password = "123456789"`.
3. **Configure Board & Upload:** Selected **AI Thinker ESP32-CAM** and port **COM3** in Arduino IDE, compiled, and uploaded the sketch.
4. **Verify IP in Serial Monitor:** Pressed the **RST** button on the board and confirmed `Camera Ready! Use 'http://192.168.4.1' to connect` printed at `115200` baud.
5. **Connect & Stream:** Connected a client device to the `ESP32-CAM` Wi-Fi network, navigated to `http://192.168.4.1` in a web browser, and clicked **Start Stream**.

## Issues Encountered & Solutions
* **Sketch Compilation / Missing Files from ZIP Archive:**
  * *Issue:* Opening `CameraWebServer_Access_Point.ino` directly from inside the `.zip` archive prevented Arduino IDE from finding `camera_pins.h` and the web server files.
  * *Solution:* Extracted the full `.zip` folder first before opening and compiling the `.ino` sketch.
* **Serial Monitor Printed `http://0.0.0.0` & Browser Timeout (`ERR_CONNECTION_TIMED_OUT`):**
  * *Issue:* After uploading, the Serial Monitor printed `Camera Ready! Use 'http://0.0.0.0' to connect` and navigating to `http://192.168.4.1` timed out.
  * *Solution:* Updated line 143 in `CameraWebServer_Access_Point.ino` from `Serial.print(WiFi.localIP());` (which returns `0.0.0.0` when not connected to an external router) to `Serial.print(WiFi.softAPIP());`, then re-uploaded the sketch and reset the board so the SoftAP IP `192.168.4.1` initialized and displayed properly.

## Result Screenshot
![ESP32-CAM Access Point Web Server](Screenshot%202026-12-02%20161151.png)
