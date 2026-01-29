# Linux-SteamOS-Streamer

A low-latency screen streaming tool designed for **Bazzite**, **SteamOS**, and Linux handhelds. This application leverages **GStreamer** (with Hardware Acceleration/VAAPI) and **PipeWire** to stream your gameplay or desktop to an Android device via UDP.

Now supports both **HEVC (H.265)** and **H.264** codecs with a user-friendly Python (Tkinter) interface.

## 🚀 Features

* **Dual Codec Support:** Choose between **HEVC (H.265)** for efficiency or **H.264** for maximum compatibility.
* **Hardware Acceleration:** Utilizes `vaapih265enc` and `vaapih264enc` (Intel/AMD) for minimal performance impact on your handheld.
* **GUI Interface:** Built with Python (Tkinter) for easy configuration without editing code.
* **PipeWire & Portal Support:** Captures Game Mode (Gamescope) or Desktop Mode reliably.
* **Android Companion:** Seamlessly connects with the companion Android App.

---

## 🛠️ Requirements & Dependencies

To run this script, you need a Linux environment with **Python 3**, **Tkinter**, **GStreamer**, and the **VAAPI** plugins installed.

### ❗ Critical: Installing Dependencies

You must install the video encoders and the GUI framework for the script to launch and stream without lag.

#### 1. For **Bazzite** (Fedora Atomic / Silverblue)

Since Bazzite is an immutable OS, you must layer these packages and reboot.

* **`python3-tkinter`**: Required for the graphical interface.
* **`gstreamer1-vaapi`**: Required for HEVC/H.265 hardware encoding.
* **`gstreamer1-plugin-openh264`**: Required for H.264 encoding.

Run the following command in your terminal:

```bash
# Install the GUI library and Video Codecs
rpm-ostree install gstreamer1-vaapi gstreamer1-plugin-openh264 python3-tkinter

# Important: Reboot your system to apply changes
systemctl reboot

```

*Note: If you encounter an error saying `libva-utils` is already provided, do not include it in the install command.*

#### 2. For **SteamOS** (Arch Linux based)

*Note: You might need to disable the read-only file system temporarily.*

```bash
# Unlock filesystem
sudo steamos-readonly disable

# Initialize keyring
sudo pacman -Sy archlinux-keyring

# Install Python TK, GStreamer, and VAAPI plugins
sudo pacman -S tk python-gobject gst-python \
    gstreamer gst-plugins-base gst-plugins-good \
    gst-plugins-bad gst-plugins-ugly gst-libav \
    gstreamer-vaapi pipewire wireplumber

# Verify HEVC installation:
gst-inspect-1.0 vaapih265enc

```

---

## 📥 Installation & Setup

### Step 1: Download the Script

Save the code as `Linux_SteamOS_Streamer.sh` in your desired folder (e.g., `~/Desktop` or `~/Home`).

### Step 2: Make it Executable

You must grant the file permission to execute as a program. Open your terminal in the file's location and run:

```bash
chmod +x Linux_SteamOS_Streamer.sh

```

### Step 3: Run the App

You can now launch the streamer directly from the terminal to test it:

```bash
./Linux_SteamOS_Streamer.sh

```

*or if that fails:*

```bash
python3 Linux_SteamOS_Streamer.sh

```

---

## 🎮 How to Add to Steam (Game Mode)

To use this script in **Gaming Mode**, you need to add it to your Steam Library as a "Non-Steam Game".

### For **Bazzite** Users (Easy Method)

1. Locate `Linux_SteamOS_Streamer.sh` in your file manager (Dolphin).
2. **Right-click** the file.
3. Select **"Add to Steam"**.
4. It will automatically appear in your Library under "Non-Steam".

### For **SteamOS** Users (Manual Method)

1. Switch to **Desktop Mode**.
2. Open the **Steam** desktop application.
3. Click the **"Games"** menu in the top bar.
4. Select **"Add a Non-Steam Game to My Library..."**.
5. Click **"Browse..."**.
6. **Important:** In the file browser window, change the "File type" dropdown from "Applications" to **"All Files"**.
7. Navigate to where you saved `Linux_SteamOS_Streamer.sh`, select it, and click **Open**.
8. Click **"Add Selected Programs"**.

---

## ⚠️ Troubleshooting

* **"ModuleNotFoundError: No module named 'tkinter'":**
You are missing the Python GUI library.
* **Bazzite:** Run `rpm-ostree install python3-tkinter` and reboot.
* **SteamOS:** Run `sudo pacman -S tk`.


* **"element 'vaapih265enc' not found":**
You are missing the hardware acceleration drivers. Please refer to the **Requirements** section above and install `gstreamer1-vaapi`.
* **Script doesn't launch in Steam:**
Make sure you ran `chmod +x Linux_SteamOS_Streamer.sh` in the terminal before adding it to Steam.
* **Black Screen in Game Mode:**
Ensure a game is actively running. The script relies on the `gamescope` process or PipeWire portal to capture the frame.

---

## 📜 License

Open Source. Feel free to modify and distribute.
