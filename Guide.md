# 🛠️ Technical Guide: Building the "Zero-Cost" Private Cloud
This document outlines the step-by-step implementation of a home server on legacy hardware (Intel i3-7020U, 4GB RAM), replacing Windows 10 with a containerized Linux infrastructure.

## 1. Operating System: The Shift to Linux
**Goal:** Remove the overhead of Windows 10 (which uses 2GB+ RAM just to idle) and replace it with a lightweight, server-grade OS.

**OS Choice:** Debian 12 (Bookworm).

**Desktop Environment:** XFCE. We chose XFCE because it is extremely lightweight, using only ~400MB of RAM at idle, leaving the remaining ~3.5GB for our Docker containers.

**Implementation Steps:**
Flashed the Debian 12 "Netinst" ISO to a USB drive using Rufus.

Booted the laptop from USB and wiped the Windows partitions completely.

**Partitioning:** Used the entire 2TB SSD for the Linux filesystem (Ext4).

**Software Selection:** During install, we selected only:

SSH Server (for remote terminal access).

Standard System Utilities.

XFCE (for the lightweight GUI).

**Post-Install Optimization:**

Prevented the laptop from sleeping when the lid is closed by editing /etc/systemd/logind.conf:

Restarted the service: sudo systemctl restart systemd-logind.

## 2. The Dashboard: Installing CasaOS
**Goal:** Create a visual management interface for Docker containers so we don't have to manage everything via command line.

Why CasaOS? It provides a "One-Click" Docker interface and visualizes storage/CPU/RAM usage in real-time, which is critical for a low-RAM build.

**Implementation Steps:**
Opened the terminal and ran the installation script:

Accessed the dashboard via the browser at http://[SERVER-IP].

## 3. Photo Backup: Immich (Optimized for 4GB RAM)
**Goal:** Replace Google Photos without crashing the server. Immich's machine learning (ML) components are heavy on RAM.

**Implementation Steps:**
**Custom Install:** Instead of the default "One-Click" install (which loads everything), we used a Custom Docker Import to have control over the stack.

**The RAM-Saving Configuration:**

We accessed the container settings in CasaOS.

**Machine Learning Control:** We explicitly kept the Machine Learning usage low (or disabled initially) to prevent the immich-machine-learning container from consuming 1GB+ of RAM during idle.

**Future Optimization:** In the docker-compose.yml, we can set deploy.resources.limits.memory to cap the ML service, or simply stop that specific container when not actively importing photos.

## 4. Cloud Storage: Nextcloud (Lightweight Config)
**Goal:** Replace Google Drive for file storage and sharing.

**Implementation Steps:**
Installed Nextcloud via the CasaOS App Store.

**Port Conflict Resolution:** Nextcloud typically defaults to Port 80, but since CasaOS uses Port 80, it automatically bridged it to a safe port (e.g., 8080).

**Lightweight Usage:**

We are using the SQLite database (default for simple setups) instead of spinning up a heavy separate MariaDB/PostgreSQL container. This saves significant RAM (approx. 300-500MB) compared to running a full dedicated database server.

## 5. Media Streaming: Jellyfin (The Engineering Challenge)
**Goal:** Replace Netflix. Stream 1080p movies to a phone without buffering. Challenge: The CPU (i3-7020U) is too weak to transcode video via software. We needed to unlock the Intel QuickSync (QSV) hardware.

**Implementation Steps:**
**Driver Verification:** Verified the specific Intel GPU render node existed:

**The Permission Fix (Crucial):** By default, the Docker container was "locked out" of the GPU. We unlocked it on the host:

The "Nuclear" Install: We deleted the standard container and ran a custom Docker command to forcefully map the hardware:

The "Ghost Folder" Fix:

**Issue:** Jellyfin saw an empty /media folder.

**Fix:** We mapped the host path /DATA/Files/Media directly to the container's /media path using the -v flag above.

### Enabling QSV:

In Jellyfin Dashboard > Playback: Changed "Hardware Acceleration" to Intel QuickSync (QSV).

## 6. Automated Downloads: qBittorrent
**Goal:** Automate media acquisition directly into the streaming folder.

**Implementation Steps:**
Installed qBittorrent via CasaOS.

**Port Conflict Fix:**

Nextcloud was already using Port 8080.

We changed qBittorrent's Web UI port to 8081 in the CasaOS settings to avoid a crash.

**Path Mapping:**

Configured the "Default Save Path" inside qBittorrent to /media/Movies.

Since we mapped the volumes correctly in Step 5, files downloaded here instantly appear in Jellyfin.

```
Immmich YAML

name: immich
services:
  database:
    cpu_shares: 90
    command:
      - postgres
      - -c
      - shared_preload_libraries=vectors.so
      - -c
      - search_path="", public, vectors
      - -c
      - logging_collector=on
      - -c
      - max_wal_size=2GB
      - -c
      - shared_buffers=512MB
      - -c
      - wal_compression=on
    container_name: immich-postgres
    deploy:
      resources:
        limits:
          memory: 3830M
    environment:
      - POSTGRES_DB=immich
      - POSTGRES_INITDB_ARGS=--data-checksums
      - POSTGRES_PASSWORD=postgres
      - POSTGRES_USER=postgres
    hostname: immich-postgres
    healthcheck:
      test:
        - CMD-SHELL
        - pg_isready --dbname='immich' --username='postgres' || exit 1;
          Chksum="$(psql --dbname='immich' --username='postgres' --tuples-only
          --no-align --command='SELECT COALESCE(SUM(checksum_failures), 0) FROM
          pg_stat_database')"; echo "checksum failure count is "; [ "" = '0' ]
          || exit 1
      interval: 5m0s
      start_period: 5m0s
      start_interval: 30s
    image: docker.io/tensorchord/pgvecto-rs:pg14-v0.2.0@sha256:739cdd626151ff1f796dc95a6591b55a714f341c737e27f045019ceabf8e8c52
    labels:
      icon: https://cdn.jsdelivr.net/gh/IceWhaleTech/CasaOS-AppStore@main/Apps/Immich/icon.png
    restart: unless-stopped
    volumes:
      - type: bind
        source: /DATA/AppData/Data/Photos/Database
        target: /var/lib/postgresql/data
        bind:
          create_host_path: true
    ports: []
    devices: []
    cap_add: []
    networks:
      - immich
    privileged: false
  immich-server:
    cpu_shares: 90
    command: []
    container_name: immich-server
    depends_on:
      database:
        condition: service_started
        required: true
      redis:
        condition: service_started
        required: true
    deploy:
      resources:
        limits:
          memory: 3830M
        reservations:
          memory: "1073741824"
    environment:
      - DB_DATABASE_NAME=immich
      - DB_PASSWORD=postgres
      - DB_USERNAME=postgres
    hostname: immich-server
    healthcheck: {}
    image: altran1502/immich-server:v2.4.1
    labels:
      icon: https://cdn.jsdelivr.net/gh/IceWhaleTech/CasaOS-AppStore@main/Apps/Immich/icon.png
    ports:
      - mode: ingress
        target: 2283
        published: "2283"
        protocol: tcp
    restart: unless-stopped
    volumes:
      - type: bind
        source: /DATA/AppData/Data/Photos
        target: /usr/src/app/upload
        bind:
          create_host_path: true
      - type: bind
        source: /etc/localtime
        target: /etc/localtime
        read_only: true
        bind:
          create_host_path: true
    devices: []
    cap_add: []
    networks:
      - immich
    privileged: false
  redis:
    cpu_shares: 90
    command: []
    container_name: immich-redis
    deploy:
      resources:
        limits:
          memory: 3830M
    hostname: immich-redis
    healthcheck:
      test:
        - CMD-SHELL
        - redis-cli ping || exit 1
    image: docker.io/redis:6.2-alpine@sha256:148bb5411c184abd288d9aaed139c98123eeb8824c5d3fce03cf721db58066d8
    labels:
      icon: https://cdn.jsdelivr.net/gh/IceWhaleTech/CasaOS-AppStore@main/Apps/Immich/icon.png
    restart: unless-stopped
    volumes:
      - type: bind
        source: /DATA/AppData/immich/redis
        target: /data
        bind:
          create_host_path: true
    ports: []
    devices: []
    cap_add: []
    environment: []
    networks:
      - immich
    privileged: false
networks:
  immich:
    name: immich
x-casaos:
  architectures:
    - amd64
    - arm64
  author: Cp0204
  category: Gallery
  description:
    de_DE: >
      Immich: Revolutionieren Sie Ihr Medien-Erlebnis zu Hause
```

```
NextCloud YAML

name: nextcloud
services:
  nextcloud:
    cpu_shares: 90
    command: []
    container_name: nextcloud
    deploy:
      resources:
        limits:
          memory: 3830M
    hostname: nextcloud
    image: nextcloud:latest
    labels:
      icon: https://icon.casaos.io/main/all/nextcloud.png
    ports:
      - target: 80
        published: "8080"
        protocol: tcp
    restart: always
    volumes:
      - type: bind
        source: /DATA/AppData/nextcloud/html
        target: /var/www/html
      - type: bind
        source: /DATA/Files/Nextcloud_Data
        target: /var/www/html/data
    devices: []
    cap_add: []
    environment: []
    network_mode: bridge
    privileged: false
x-casaos:
  author: self
  category: self
  hostname: ""
  icon: https://icon.casaos.io/main/all/nextcloud.png
  index: /
  is_uncontrolled: false
  port_map: "8080"
  scheme: http
  store_app_id: nextcloud
  title:
    custom: ""
    en_us: nextcloud
```

```
Jellyfin YAML

name: jellyfin
services:
  jellyfin:
    cpu_shares: 90
    command: []
    deploy:
      resources:
        limits:
          memory: 3830M
    devices:
      - /dev/dri:/dev/dri
    environment:
      - DEBIAN_FRONTEND=noninteractive
      - HEALTHCHECK_URL=http://localhost:8096/health
      - JELLYFIN_CACHE_DIR=/cache
      - JELLYFIN_CONFIG_DIR=/config/config
      - JELLYFIN_DATA_DIR=/config
      - JELLYFIN_FFMPEG=/usr/lib/jellyfin-ffmpeg/ffmpeg
      - JELLYFIN_LOG_DIR=/config/log
      - JELLYFIN_WEB_DIR=/jellyfin/jellyfin-web
      - LANG=en_US.UTF-8
      - LANGUAGE=en_US:en
      - LC_ALL=en_US.UTF-8
      - LD_PRELOAD=/usr/lib/jellyfin/libjemalloc.so.2
      - MALLOC_TRIM_THRESHOLD_=131072
      - NVIDIA_DRIVER_CAPABILITIES=compute,video,utility
      - NVIDIA_VISIBLE_DEVICES=all
      - PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
      - XDG_CACHE_HOME=/cache
    image: jellyfin/jellyfin:latest
    labels:
      icon: https://cdn.jsdelivr.net/gh/walkxcode/dashboard-icons/png/jellyfin.png
    restart: unless-stopped
    volumes:
      - type: bind
        source: /DATA/AppData/jellyfin/config
        target: /config
      - type: bind
        source: /DATA/AppData/jellyfin/cache
        target: /cache
      - type: bind
        source: /DATA/Files/Media
        target: /media
    x-casaos:
      devices:
        - container: /dev/dri
          description:
            en_us: ""
      envs:
        - container: PATH
          description:
            en_us: ""
        - container: HEALTHCHECK_URL
          description:
            en_us: ""
        - container: DEBIAN_FRONTEND
          description:
            en_us: ""
        - container: LC_ALL
          description:
            en_us: ""
        - container: LANG
          description:
            en_us: ""
        - container: LANGUAGE
          description:
            en_us: ""
        - container: JELLYFIN_DATA_DIR
          description:
            en_us: ""
        - container: JELLYFIN_CACHE_DIR
          description:
            en_us: ""
        - container: JELLYFIN_CONFIG_DIR
          description:
            en_us: ""
        - container: JELLYFIN_LOG_DIR
          description:
            en_us: ""
        - container: JELLYFIN_WEB_DIR
          description:
            en_us: ""
        - container: JELLYFIN_FFMPEG
          description:
            en_us: ""
        - container: XDG_CACHE_HOME
          description:
            en_us: ""
        - container: MALLOC_TRIM_THRESHOLD_
          description:
            en_us: ""
        - container: NVIDIA_VISIBLE_DEVICES
          description:
            en_us: ""
        - container: NVIDIA_DRIVER_CAPABILITIES
          description:
            en_us: ""
        - container: LD_PRELOAD
          description:
            en_us: ""
      image: ""
      volumes:
        - container: /config
          description:
            en_us: ""
        - container: /cache
          description:
            en_us: ""
        - container: /media
          description:
            en_us: ""
    ports: []
    cap_add: []
    network_mode: host
    privileged: false
    container_name: ""
    hostname: ""
x-casaos:
  architectures:
    - amd64
  author: CasaOS User
  category: unknown
  description:
    en_us: ""
  developer: unknown
  hostname: ""
  icon: https://cdn.jsdelivr.net/gh/walkxcode/dashboard-icons/png/jellyfin.png
  image: null
  index: /
  is_uncontrolled: false
  main: jellyfin
  port_map: "8096"
  scheme: http
  store_app_id: jellyfin
  tagline:
    en_us: This is a compose app converted from a legacy app (CasaOS v0.4.3 or
      earlier)
  thumbnail: ""
  tips:
    custom: This is a compose app converted from a legacy app (CasaOS v0.4.3 or
      earlier)
  title:
    custom: ""
    en_us: jellyfin
```

```
QBit Torrent YAML

name: qbittorrent
services:
  qbittorrent:
    cpu_shares: 90
    command: []
    container_name: qbittorrent
    deploy:
      resources:
        limits:
          memory: 3830M
    environment:
      - PGID=1000
      - PUID=1000
      - TZ=Asia/Kolkata
      - WEBUI_PORT=8080
    hostname: qbittorrent
    image: lscr.io/linuxserver/qbittorrent:latest
    labels:
      icon: https://icon.casaos.io/main/all/qbittorrent.png
    ports:
      - target: 8080
        published: "8081"
        protocol: tcp
      - target: 6881
        published: "6881"
        protocol: tcp
      - target: 6881
        published: "6881"
        protocol: udp
    restart: unless-stopped
    volumes:
      - type: bind
        source: /DATA/AppData/qbittorrent/config
        target: /config
      - type: bind
        source: /DATA/Downloads
        target: /downloads
      - type: bind
        source: /DATA/Media
        target: /media
    devices: []
    cap_add: []
    network_mode: bridge
    privileged: false
x-casaos:
  author: self
  category: self
  hostname: ""
  icon: https://icon.casaos.io/main/all/qbittorrent.png
  index: /
  is_uncontrolled: false
  port_map: "8081"
  scheme: http
  store_app_id: qbittorrent
  title:
    custom: ""
    en_us: qbittorrent
```
