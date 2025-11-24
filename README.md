The Ultimate Servarr Stack Guide (Proxmox + Ubuntu + Docker)A "Golden Path" guide to setting up a secure, automated media stack on a Proxmox Ubuntu VM using Docker Compose, ProtonVPN, and a QNAP NAS.ArchitectureHost: Proxmox VM (Ubuntu Server 24.04)Storage: QNAP NAS (Mounted via NFSv4.0)Network: ProtonVPN (WireGuard) + FlareSolverr (Captcha Solver)Stack: Sonarr, Radarr, Prowlarr, qBittorrent, GluetunPhase 1: OS Preparation & Docker InstallRun these commands on a fresh Ubuntu VM to install the official Docker engine and prepare the system.# 1. Update & Install Dependencies
sudo apt update && sudo apt upgrade -y
sudo apt install ca-certificates curl gnupg nfs-common -y

# 2. Add Docker's Official GPG Key
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL [https://download.docker.com/linux/ubuntu/gpg](https://download.docker.com/linux/ubuntu/gpg) | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# 3. Add the Repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] [https://download.docker.com/linux/ubuntu](https://download.docker.com/linux/ubuntu) \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 4. Install Docker Engine
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y

# 5. Fix User Permissions (So you don't need 'sudo' for docker)
sudo usermod -aG docker $USER
newgrp docker
Phase 2: Storage Setup (QNAP NAS)We are using NFSv4.0 for stability on QNAP.1. Create the local mount point:sudo mkdir -p /mnt/media
2. Configure Auto-Mount:Open the fstab table:sudo nano /etc/fstab
Add this line to the bottom:192.168.1.239:/Media  /mnt/media  nfs  nfsvers=4.0,defaults  0  0
3. Test the Mount:sudo mount -a
ls /mnt/media
Phase 3: The Docker StackThis file creates the entire ecosystem, including the VPN tunnel and FlareSolverr.1. Create the directory:mkdir -p ~/arr-stack
cd ~/arr-stack
nano docker-compose.yml
2. Docker Compose Configuration:(Replace YOUR_PRIVATE_KEY_HERE with your Proton WireGuard Private Key)services:
  # --- VPN GATEWAY ---
  gluetun:
    image: qmcgaw/gluetun
    container_name: gluetun
    cap_add:
      - NET_ADMIN
    environment:
      - VPN_SERVICE_PROVIDER=protonvpn
      - VPN_TYPE=wireguard
      - WIREGUARD_PRIVATE_KEY=YOUR_PRIVATE_KEY_HERE
      - SERVER_COUNTRIES=United States
      - VPN_PORT_FORWARDING=on
    ports:
      - 8080:8080 # qBittorrent WebUI
      - 9696:9696 # Prowlarr WebUI
    volumes:
      - ./gluetun:/gluetun
    restart: always

  # --- CAPTCHA SOLVER (Inside VPN) ---
  flaresolverr:
    image: ghcr.io/flaresolverr/flaresolverr:latest
    container_name: flaresolverr
    network_mode: service:gluetun
    environment:
      - LOG_LEVEL=info
      - LOG_HTML=false
      - CAPTCHA_SOLVER=none
      - TZ=America/New_York
    restart: unless-stopped

  # --- DOWNLOAD CLIENT ---
  qbittorrent:
    image: lscr.io/linuxserver/qbittorrent:latest
    container_name: qbittorrent
    network_mode: service:gluetun
    environment:
      - PUID=1000
      - PGID=1000
      - WEBUI_PORT=8080
    volumes:
      - ./config/qbittorrent:/config
      - /mnt/media:/data # Direct map to NAS root
    restart: unless-stopped

  # --- MEDIA MANAGEMENT ---
  sonarr:
    image: lscr.io/linuxserver/sonarr:latest
    container_name: sonarr
    environment:
      - PUID=1000
      - PGID=1000
    volumes:
      - ./config/sonarr:/config
      - /mnt/media:/data
    ports:
      - 8989:8989
    depends_on:
      - qbittorrent
    restart: unless-stopped

  radarr:
    image: lscr.io/linuxserver/radarr:latest
    container_name: radarr
    environment:
      - PUID=1000
      - PGID=1000
    volumes:
      - ./config/radarr:/config
      - /mnt/media:/data
    ports:
      - 7878:7878
    depends_on:
      - qbittorrent
    restart: unless-stopped

  prowlarr:
    image: lscr.io/linuxserver/prowlarr:latest
    container_name: prowlarr
    network_mode: service:gluetun
    environment:
      - PUID=1000
      - PGID=1000
    volumes:
      - ./config/prowlarr:/config
    restart: unless-stopped
3. Launch:docker compose up -d
Phase 4: Application Configuration1. qBittorrent (http://<IP>:8080)Login: Get password via docker logs qbittorrent. Change in Tools > Options > Web UI.Downloads: Set Default Save Path to /data/torrents.Seeding Limits: Set "Then/Action" to Stop torrent. DO NOT set to "Remove".Speed: Cap upload rate (e.g., 8000 KiB/s).2. Prowlarr (http://<IP>:9696)Add Indexers: Add your public trackers (1337x, etc.).Setup FlareSolverr:Settings > Indexers > Proxies > + FlareSolverr.Host: http://localhost:8191.Tag: flaresolverr.Apply: Edit specific indexers and add the flaresolverr tag.Connect Apps:Settings > Apps > + Sonarr: Server http://sonarr:8989, Prowlarr Server http://gluetun:9696.Settings > Apps > + Radarr: Server http://radarr:7878, Prowlarr Server http://gluetun:9696.3. Sonarr & Radarr (:8989 & :7878)Media Management: Check "Use Hardlinks instead of Copy".Download Client:Add qBittorrent.Host: gluetun. Port: 8080.Check Remove Completed.Root Folders:Movies: /data/Media (Note the capital 'M').TV: /data/media/tv.Connections: Add Plex Media Server so it notifies on download.Phase 5: Library Cleanup (Python Script)Use this script to organize "Flat Folders" (loose files) into proper Name (Year) folders for Radarr.1. Create Script:nano ~/organize_movies.py
2. Paste Code:import os
import shutil
import re

# --- CONFIGURATION ---
# UPDATE THIS to match your NAS path for movies
SOURCE_DIR = "/mnt/media/Media" 
# Set to True to test, False to execute
DRY_RUN = True 

VIDEO_EXTS = ['.mp4', '.mkv', '.avi', '.m4v']
EXTRA_EXTS = ['.srt', '.sub', '.idx']

def clean_name(name):
    name = name.replace('.', ' ')
    name = name.strip()
    return name

def organize():
    print(f"Scanning: {SOURCE_DIR}")
    print(f"Dry Run: {DRY_RUN}\n")

    if not os.path.exists(SOURCE_DIR):
        print("Error: Directory not found!")
        return

    files = [f for f in os.listdir(SOURCE_DIR) if os.path.isfile(os.path.join(SOURCE_DIR, f))]

    for filename in files:
        name, ext = os.path.splitext(filename)
        if ext.lower() not in VIDEO_EXTS and ext.lower() not in EXTRA_EXTS:
            continue

        # Look for 4-digit year
        match = re.search(r'^(.*?)[\.\s\(]*(\d{4})', name)
        
        if match:
            movie_name = clean_name(match.group(1))
            year = match.group(2)
            folder_name = f"{movie_name} ({year})"
            folder_path = os.path.join(SOURCE_DIR, folder_name)
            src_file = os.path.join(SOURCE_DIR, filename)
            dest_file = os.path.join(folder_path, filename)

            if DRY_RUN:
                print(f"[DRY RUN] Would move: {filename} -> {folder_name}/{filename}")
            else:
                if not os.path.exists(folder_path):
                    os.makedirs(folder_path)
                shutil.move(src_file, dest_file)
                print(f"Moved: {filename}")
        else:
            print(f"SKIPPING (No Year): {filename}")

if __name__ == "__main__":
    organize()
3. Run:python3 ~/organize_movies.py
Phase 6: MaintenanceTo Update Everything:Run this once a month:cd ~/arr-stack
docker compose pull && docker compose up -d
Backup:Use Proxmox Backup (Snapshot or Scheduled Backup) to save the entire VM.Kill Switch Test:Periodically add the Magnet Link from ipleak.net to qBittorrent to ensure it shows a VPN IP.
