# Hevc-Streamer-SteamOS-Linux

A low-latency screen streaming tool designed for **Bazzite**, **SteamOS**, and Linux handhelds. This **Shell Script** application leverages **GStreamer** (with Hardware Acceleration/VAAPI) and **PipeWire** to stream your gameplay or desktop to an Android device via UDP.

## 🚀 Features

* **HEVC/H.265 Encoding:** High quality, low bandwidth streaming.
* **Hardware Acceleration:** Utilizes `vaapih265enc` (Intel/AMD) for minimal performance impact on your handheld.
* **PipeWire & Portal Support:** Captures Game Mode (Gamescope) or Desktop Mode reliably.
* **Android Companion:** Seamlessly connects with the companion Android App.

---

## 🛠️ Requirements & Dependencies

To run this script, you need a Linux environment with **GStreamer** and the **VAAPI** plugins installed.

### ❗ Critical: Installing Hardware Acceleration (`vaapih265enc`)

For the script to work without lag, you **must** have the `vaapih265enc` plugin installed. This allows your GPU to handle the video encoding instead of your CPU.

#### 1. For **SteamOS** (Arch Linux based)

*Note: You might need to disable the read-only file system temporarily.*

```bash
# Unlock filesystem (if necessary)
sudo steamos-readonly disable

# 1. Update your keyring to avoid conflicts
sudo pacman -Sy archlinux-keyring

# 2. Install GStreamer and the VAAPI plugin (Required for vaapih265enc)
sudo pacman -S gstreamer gst-plugins-base gst-plugins-good \
    gst-plugins-bad gst-plugins-ugly gst-libav \
    gstreamer-vaapi pipewire wireplumber

# Verify installation:
gst-inspect-1.0 vaapih265enc
# (If this command returns information, you are ready to go!)

```

#### 2. For **Bazzite** (Fedora Atomic based)

Bazzite usually includes most drivers, but you must ensure `gstreamer1-vaapi` is layered.

```bash
# Install via rpm-ostree (requires a reboot to take effect)
rpm-ostree install gstreamer1-plugins-base gstreamer1-plugins-good \
    gstreamer1-plugins-bad-free gstreamer1-plugins-ugly-free \
    gstreamer1-vaapi

# Reboot your system
systemctl reboot

```

---

## 📥 Installation & Setup

### Step 1: Download the Script

Save the code as `hevc_streamer.sh` in your desired folder (e.g., `~/Desktop` or `~/Home`).

### Step 2: Make it Executable

You must grant the file permission to execute as a program. Open your terminal in the file's location and run:

```bash
chmod +x hevc_streamer.sh

```

### Step 3: Run the App

You can now launch the streamer directly from the terminal:

```bash
./hevc_streamer.sh

```

---

## 🎮 How to Add to Steam (Game Mode)

To use this script in **Gaming Mode**, you need to add it to your Steam Library as a "Non-Steam Game".

### For **Bazzite** Users (Easy Method)

1. Locate `hevc_streamer.sh` in your file manager (Dolphin).
2. **Right-click** the file.
3. Select **"Add to Steam"**.
4. It will automatically appear in your Library under "Non-Steam".

### For **SteamOS** Users (Manual Method)

1. Switch to **Desktop Mode**.
2. Open the **Steam** desktop application.
3. Click the **"Games"** menu in the top bar (or "Add a Game" in the bottom left corner).
4. Select **"Add a Non-Steam Game to My Library..."**.
5. Click **"Browse..."**.
6. **Important:** In the file browser window, change the "File type" dropdown from "Applications" to **"All Files"**.
7. Navigate to where you saved `hevc_streamer.sh`, select it, and click **Open**.
8. Click **"Add Selected Programs"**.
9. Return to **Gaming Mode**. You will find the script in the **Library > Non-Steam** tab.

---

## 🎮 How to Use

1. **Launch:** Run `./hevc_streamer.sh` (or launch from Steam).
2. **Configuration:**
* **Target IP:** The script may ask for the IP address of your Android device.
* **Port:** Default is typically `5000` or `5555`.


3. **Select Mode:**
* **Game Mode:** The script will attempt to hook into `gamescope` (Best for Steam Deck/Legion Go gaming).
* **Desktop Mode:** Uses the standard XDG Desktop Portal.


4. **Receiver:** Ensure your Android device is listening (Open the Android App).

---

## ⚠️ Troubleshooting

* **"element 'vaapih265enc' not found":**
You are missing the hardware acceleration drivers. Please refer to the **"Critical: Installing Hardware Acceleration"** section above and install `gstreamer-vaapi` (Arch) or `gstreamer1-vaapi` (Fedora).
* **Script doesn't launch in Steam:**
Make sure you ran `chmod +x hevc_streamer.sh` in the terminal before adding it to Steam.
* **Black Screen in Game Mode:**
Ensure a game is actively running. The script relies on the `gamescope` process to capture the frame.

---

## 📜 License

Open Source. Feel free to modify and distribute.

---
