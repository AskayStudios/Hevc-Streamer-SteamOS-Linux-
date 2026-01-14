# Hevc-Streamer-SteamOS-Linux-

A low-latency screen streaming tool designed for **Bazzite**, **SteamOS**, and Linux handhelds. This Python application uses **GStreamer** (with Hardware Acceleration/VAAPI) and **PipeWire** to stream your gameplay or desktop to an Android device via UDP.

## 🚀 Features

* **HEVC/H.265 Encoding:** High quality, low bandwidth.
* **Hardware Acceleration:** Uses `vaapih265enc` (Intel/AMD) for minimal performance impact.
* **PipeWire & Portal Support:** Captures Game Mode (Gamescope) or Desktop Mode reliably.
* **Android Companion:** Includes a quick link to the companion Android App on the Play Store.

---

## 🛠️ Requirements & Dependencies

To run this script, you need Python 3 and GStreamer libraries installed on your system.

### 1. System Dependencies (Sudo)

Depending on your operating system, run the following commands in your terminal (Konsole):

#### For **SteamOS** (Arch Linux based)

*Note: You might need to disable the read-only file system temporarily or install these in a distrobox/nix environment if the main OS is locked.*

```bash
# Unlock filesystem (if necessary, proceed with caution)
sudo steamos-readonly disable

# Install Python and GStreamer plugins
sudo pacman -S python python-gobject gst-python \
    gstreamer gst-plugins-base gst-plugins-good \
    gst-plugins-bad gst-plugins-ugly gst-libav \
    pipewire pipewire-media-session python-pip tk

```

#### For **Bazzite** (Fedora Atomic based)

Bazzite usually comes with most drivers, but if you are missing Python libraries or GStreamer tools:

```bash
# Install via rpm-ostree (requires reboot after)
rpm-ostree install python3-gobject python3-tkinter \
    gstreamer1-plugins-base gstreamer1-plugins-good \
    gstreamer1-plugins-bad-free gstreamer1-plugins-ugly-free \
    gstreamer1-vaapi python3-dbus

```

### 2. Python Libraries

The script uses standard libraries, but ensure you have `dbus-python` and `PyGObject`:

```bash
pip install pygobject dbus-python

```

---

## 📦 Flatpak Configuration (Important)

If you are running this script inside a **Flatpak environment** (like a Python IDE installed via Flatpak or a customized container), you must grant it permission to access the **Wayland display**, **PipeWire**, and **Network**.

Install **Flatseal** (available in Discover Store) and enable the following for your runner:

* **Socket:** `Wayland`, `Fallback to X11`, `System Bus`, `Session Bus`.
* **Filesystem:** Access to where you saved the script.
* **Device:** `All devices` (for GPU encoding).

*Ideally, run this script natively on the host for the best performance and access to `pw-dump`.*

---

## 📥 Installation & Setup

### Step 1: Download the Script

Save the code as `bazzite_streamer.py` in your desired folder (e.g., `~/Desktop`).

### Step 2: Make it Executable (`chmod`)

You need to give the file permission to run as a program. Open your terminal in the folder where the file is located and run:

```bash
chmod +x bazzite_streamer.py

```

### Step 3: Run the App

You can now run it directly from the terminal:

```bash
./bazzite_streamer.py

```

*Or run it with python directly:*

```bash
python3 bazzite_streamer.py

```

---

## 🎮 How to Use

1. **Launch the App:** Open `bazzite_streamer.py`.
2. **Select Language:** Choose TR or EN (top right).
3. **Get the Receiver:** Click the **"Android App"** button (top right) to download the receiver app from the Play Store.
4. **Configure:**
* **Android IP:** Enter the local IP address of your phone/tablet.
* **Bitrate/FPS:** Default settings (3000kbps / 60FPS) are good for most networks.


5. **Select Mode:**
* **Game Mode:** Uses `gamescope` (Best for Gaming Mode on Deck/Legion Go).
* **Desktop Mode:** Uses standard Screen Cast Portal.


6. **Start Stream:** Click "START STREAM".

---

## ⚠️ Troubleshooting

* **"Gstreamer/gi not found":** You are missing the `python-gobject` dependency. See the System Dependencies section.
* **Black Screen in Game Mode:** Ensure a game is actually running. The script looks for the `gamescope` process.
* **"Portal Access Failed":** When prompted, make sure to select the screen and click "Share" or "Allow" in the pop-up dialog.

---

## 📜 License

Open Source. Feel free to modify and distribute.
