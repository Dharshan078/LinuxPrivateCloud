# ☁️ Project Phoenix: From Old Laptop to Private Cloud Infrastructure

![Project Status](https://img.shields.io/badge/Status-Operational-success)
![Docker](https://img.shields.io/badge/Containerization-Docker-blue)
![Debian](https://img.shields.io/badge/OS-Debian_13-red)
![Self Hosted](https://img.shields.io/badge/Cloud-Self_Hosted-orange)

> **"Don't throw away your old hardware. Virtualize it."**

## 📖 The Story
I work as an L1 Support Engineer, but my goal is Cloud Engineering. I realized that to understand the cloud, I needed to build one from scratch—not using AWS credits, but using the "useless" hardware I already had.

I took a 7-year-old **Intel i3 laptop (4GB RAM)** destined for e-waste and converted it into a high-performance **Private Cloud** that now replaces Google Drive, Google Photos, and Netflix.

This project wasn't just about saving money; it was a deep dive into **Linux Kernel permissions, Docker container orchestration, and Hardware Acceleration.**

---

## 🏗️ Architecture & Tech Stack

| Service | Technology Used | Replaces | Status |
| :--- | :--- | :--- | :--- |
| **OS Layer** | Debian 13 (Bookworm) | Windows 10 | ✅ |
| **Orchestration** | Docker + CasaOS | Manual Installs | ✅ |
| **Media Streaming** | **Jellyfin** (w/ Intel QSV) | Netflix/Prime | ✅ |
| **Photo Backup** | **Immich** | Google Photos | ✅ |
| **Cloud Storage** | **Nextcloud** | Google Drive | ✅ |
| **Remote Access** | **Tailscale** | VPN/Port Forwarding | ✅ |
| **Monitoring** | `intel_gpu_top` + Dashboard | CloudWatch | ✅ |

---

## 💻 The Hardware (The "Underdog")
* **Device:** Lenovo Laptop (Intel Core i3-7020U @ 2.30GHz)
* **RAM:** 4GB DDR4 (Optimized to run at ~40% idle load)
* **GPU:** Intel HD Graphics 620 (Kaby Lake)
* **Storage:** 2TB Internal SSD

## Some Pics of the Phoenix Project
* Jellyfin Streaming F1
![Jellyfin Streaming F1](F1_Jellyfin.jpg)
* Intel GPU Utilization
![Intel GPU Utilization](iGPU_Utilization.png)
* CasaOS Dashboard
![CasaOS Dashboard](casaOSDashboard.png)
* Server
![Server Pic](Server.jpg)

## 🚀 Key Engineering Challenges Solved

### 1. The "Ghost Folder" Issue (Volume Mapping)
**Problem:** Jellyfin couldn't see media files even though they existed on the disk.
**Root Cause:** Docker volume mapping was pointing to an empty container directory.
**Solution:** Re-architected the storage hierarchy and mapped the host path explicitly:
`-v /DATA/Files/Media:/media`

### 2. Unlocking Hardware Transcoding (The "0% CPU" Goal)
**Problem:** Streaming 1080p video spiked the CPU to 100%, causing buffers.
**Root Cause:** The Docker container did not have permission to access the Host GPU (`/dev/dri`).
**Solution:** I had to manually modify the container permissions and pass the render device:

``` --device /dev/dri:/dev/dri
# And the critical permission fix:
sudo chmod 777 /dev/dri/renderD128
```
**Result:** CPU usage dropped from 95% to 8% during transcoding.

### 3. Global Access without Public IP
**Problem:** Needed to access files from a cafe without exposing ports 80/443 to the dangerous open internet. Solution: Implemented Tailscale mesh networking.

📸 Screenshots
(Add your screenshots here: Dashboard, Terminal showing intel_gpu_top, Phone streaming)

### 🛠️ How to Build This
I have documented the complete step-by-step guide, including the specific commands for the GPU fix.

### 4. The "Magic" - Jellyfin with Hardware Acceleration
This was the hardest part. Standard installation relies on CPU. We need to force GPU usage.

1. Check your Driver
Run this to confirm you have an Intel GPU:

2. The Permission Fix
Docker containers are "locked" by default. Unlock the GPU renderer:

3. Deploy Jellyfin (The "Nuclear" Command)
Do not use the default "App Store" install if it fails to detect GPU. Use this custom Docker command:

4. Enable QSV in Dashboard
Go to Jellyfin > Dashboard > Playback.

Hardware Acceleration: Intel QuickSync (QSV).

Check all codecs (H.264, HEVC, etc.).

### 5. Storage Automation (The *Arr Stack)
I configured qBittorrent to download directly into the Jellyfin watch folder.

qBittorrent WebUI Port: 8081 (Changed from 8080 to avoid conflict with Nextcloud).

Save Path: /media/Movies

Automation: When a download finishes, it appears in Jellyfin instantly.

### 6. Verification
To prove the system is working, install Intel GPU Tools:

Play a movie on your phone (force 480p quality).

Watch the "Video" bar in the terminal. If it moves, you are essentially a Cloud Engineer.

### ⚠️ Troubleshooting
"I moved a file but Jellyfin doesn't see it." This is usually a permission issue.

### 7. The "Port 8080" Conflict (Networking Challenge)

What happened: Both Nextcloud and qBittorrent (and many other apps) often try to fight for Port 8080.

The Fix: I successfully configured qBittorrent to use Port 8081 so Nextcloud could live peacefully on 8080.

### 8. The "4GB RAM" Constraint (Capacity Planning)

What happened: Immich is a beast. If you turn on "Machine Learning" (Face Recognition) on a 4GB laptop, it can crash the server.

The Fix: I made a conscious Architectural Decision to keep ML disabled (or managed) to ensure system stability for Jellyfin streaming.

