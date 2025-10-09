

#  Expose Local RTSP Stream Online

This small tool lets you **take any RTSP IP camera stream**, convert it to **HLS (.m3u8)** format, and **expose it securely online** using Cloudflare Tunnel — all from your local system.

---

##  What You Need

Before running this, make sure you have:

* **Node.js** and **Yarn** or **npm**
* **FFmpeg** installed (`brew install ffmpeg`)
* **http-server** package (`npm install -g http-server`)
* **Cloudflared** installed (`brew install cloudflared`)

---

##  How It Works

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

   * Runs a small web server on **[http://localhost:8080](http://localhost:8080)** serving your HLS files.
   * Opens a **Cloudflare Tunnel** and gives you a public HTTPS link to share.

3. **View Online**
   You’ll get a URL like:

   ```
   https://randomname.trycloudflare.com/index.m3u8
   ```

   Open it in **VLC** or any HLS player — your IP camera stream will play live.

---

##  Folder Structure

```
videos/
  └── ipcam/
      └── index.m3u8   ← generated stream files
```

---

##  Example Use

For example, if your IP cam URL is:

```
rtsp://192.168.1.10:554/live
```

just update the `"convert"` script in `package.json` to:

```json
"convert": "ffmpeg -i rtsp://192.168.1.10:554/live -fflags flush_packets -max_delay 5 -flags -global_header -hls_time 5 -hls_list_size 3 -vcodec copy -y videos/ipcam/index.m3u8"
```

---

**Enjoy private, secure, one-line camera streaming! 🚀**
