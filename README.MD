# PA1484 – Public Interactable Bus Timetable (Group 11)

## Introduction

The **Public Interactable Bus Timetable (PIBT)** is a public bus timetable display directly built for commuters and students in Karlskrona Sweden. It's made to be easy and fast and doesent require alot of complex searching and is na always on touchscreen display showing real-time local departures pulled by API 

### What it uses
* **Hardware:** LilyGO T-Display-AMOLED (ESP32-S3) touchscreen board
* **UI:** LVGL graphics library
* **Data:** Trafiklab RealTime API (parsed with ArduinoJson)
* **Development Environment:** PlatformIO in VS Code (C++)

### Main features
* Shows a welcome screen with project info and Group 11 team members.
* Displays live departures (line number, destination, departure time, and on-time/delayed/cancelled status) for 7 stops around Karlskrona.
* Lets the user swipe between screens, switch stops, filter by transport type (Bus, Train, Ferry), and save default preferences.
* Updates departures automatically every 60 seconds or manually via a refresh button, while showing Wi-Fi and API connection status.

---

## Getting Started

### Prerequisites
* A **LilyGO T-Display-AMOLED (ESP32-S3)** board and a USB-C cable
* **Visual Studio Code** with the **PlatformIO** extension installed
* A free API key for the **Trafiklab RealTime API**

### Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/TeddyPegg/PA1484-Group-11.git](https://github.com/TeddyPegg/PA1484-Group-11.git)
   cd PA1484-Group-11
   ```

2. **Add your credentials (`project/secrets.h`):**
   Create a file named `secrets.h` inside the `project/` folder (this file is ignored by Git so passwords and API keys stay private) and add your Wi-Fi and Trafiklab details:
   ```cpp
   #pragma once

   inline const char* WIFI_SSID = "YOUR_WIFI_SSID";
   inline const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";
   #define RealTime_API_KEY "YOUR_TRAFIKLAB_REALTIME_API_KEY"
   ```

3. **Open in PlatformIO:**
   Open the project folder in VS Code. PlatformIO will automatically download the required ESP32 board packages and libraries.

---

## Building and Running

### Build and Upload
1. Connect the ESP32 board to your computer via USB-C.
2. Click **Build** in the bottom PlatformIO toolbar to compile the code.
3. Click **Upload** to flash the program onto the board.

### Startup Procedure
1. When powered on, the board initializes the screen, loads any saved settings from flash memory, and opens the **Start Screen**.
2. It connects to Wi-Fi and fetches the first set of live departures for the active stop (default is *Campus Gräsvik*).
3. While running, it automatically checks for updated departures every **60 seconds**.

### Using the Touchscreen
* **Switch Screens:** Swipe **left** or **right** on the screen to move between the three views:
  1. **Start Screen:** Shows the project name, version, group number, and team members.
  2. **Departures Screen:** Lists upcoming departures with color-coded status (green = on time, orange = delayed, red = cancelled). Tap **Refresh** in the top-right corner to update the list right away.
  3. **Settings Screen:**
     * **Stop:** Pick from 7 stops in Karlskrona (*Campus Gräsvik*, *Karlskrona C*, *Kungsplan*, *Bergåsa Station*, *Lyckeby Centrum*, *Handelshamnen*, *Amiralitetstorget*).
     * **Transport Mode:** Filter departures by *All*, *Bus*, *Train*, or *Ferry*.
     * **Save:** Saves your chosen stop and filter to the board's memory so they stay after a restart.
     * **Reset:** Resets your selections back to the last saved settings.
     * **Status:** Shows whether Wi-Fi and live API data are connected properly.

---

## Features

- [x] **US1.1:** As a user, I want to see a starting screen displaying the project name, current program
version, group number, and members' names.
- [ ] **US1.2A:** As a user, I want to see the departure screen showing demo departure data: departure
time, line, destination, and departure status for five destinations in Karlskrona, including
Campus Gräsvik and Karlskrona Centralstation. *(replaced by live API data in US1.2B)*.
- [x] **US1.2B:** US1.2B: As a user, I want to see the departure screen showing departure data: departure time,
line, destination, and departure status for any destinations in Karlskrona using live data from
Trafiklab (https://www.trafiklab.se/sv/api/our-apis/trafiklab-realtime-apis/).
- [x] **US2.1:** As a user, I want to navigate between different screens by sliding a finger over the
touchscreen.
- [x] **US3.1:** As a user, I want to access a settings screen.
- [ ] **US3.2A:** As a user, I want to select different stops from US1.2A. *(replaced by live stop selection in US3.2B)*.
- [x] **US3.2B:**As a user, I want to select different stops from US1.2B.
- [x] **US3.3:** As a user, I want to select a transport type (bus, train, ferry, and all) using a dropdown.
- [x] **US3.4:** As a user, I want to save my current settings as the default and have them restored when
the device restarts.
- [x] **US3.5:** As a user, I want to reset my current settings to the stored default settings.
- [x] **US4.1:** As a user, I want the live departure data to update automatically in 60 seconds.
- [x] **US4.2:** As a user, I want to manually refresh the departure data.
- [x] **US4.3:** As a user, I want to see the current Wi-Fi connection and live data status on the settings
screen.