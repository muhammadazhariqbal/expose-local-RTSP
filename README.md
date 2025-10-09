# Expose Local RTSP Stream Online

This small tool lets you **take any RTSP IP camera stream**, convert it to **HLS (.m3u8)** format, and **expose it securely online** using **Cloudflare Tunnel** all from your local system.

## 🧩 Installation (Mac, Linux, Windows)

### 🍏 **For macOS (using Homebrew)**

```bash
brew install ffmpeg
brew install cloudflared
npm install -g http-server
```

---

### 🐧 **For Ubuntu / Linux**

```bash
sudo apt update
sudo apt install ffmpeg
sudo apt install cloudflared
npm install -g http-server
```

If `cloudflared` isn’t available via apt, download it directly:

```bash
wget https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb
sudo dpkg -i cloudflared-linux-amd64.deb
```

---

### 🪟 **For Windows**

Using [Chocolatey](https://chocolatey.org/install):

```bash
choco install ffmpeg
choco install cloudflared
npm install -g http-server
```

Or download binaries manually from:

- [FFmpeg.org](https://ffmpeg.org/download.html)
- [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/)

---

## How It Works

1. **Convert RTSP → HLS**

   ```bash
   yarn run convert
   ```

   This command uses FFmpeg to take your camera stream
   (e.g. `rtsp://192.168.x.x:554/live`)
   and save it as a short HLS stream inside `videos/ipcam/`.

2. **Start Local Server + Tunnel**

   ```bash
   yarn start
   ```

   This does two things:

   - Runs a small web server on **[http://localhost:8080](http://localhost:8080)** serving your HLS files.
   - Opens a **Cloudflare Tunnel** and gives you a public HTTPS link to share.

3. **View Online**
   You’ll get a URL like:

   ```
   https://randomname.trycloudflare.com/index.m3u8
   ```

   Open it in **VLC** or any HLS player — your IP camera stream will play live.

---

## Folder Structure

```
videos/
  └── ipcam/
      └── index.m3u8   ← generated stream files
```

---

## Example Use

For example, if your IP cam URL is:

```
rtsp://192.168.1.10:554/live
```

just update the `"convert"` script in `package.json` to:

```json
"convert": "ffmpeg -i rtsp://192.168.1.10:554/live -fflags flush_packets -max_delay 5 -flags -global_header -hls_time 5 -hls_list_size 3 -vcodec copy -y videos/ipcam/index.m3u8"
```

---

**Enjoy private, secure, one-line camera streaming!**
