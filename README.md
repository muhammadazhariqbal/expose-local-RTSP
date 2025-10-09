# Expose-Local RTSP to HLS Stream via Cloudflare Tunnel

This project converts an RTSP camera stream to HLS and exposes it online using a Cloudflare Tunnel.

---

## Setup & Usage

1. **Install dependencies**

```bash
yarn install
# or
npm install
```

````

Make sure **FFmpeg** is installed globally:

```bash
ffmpeg -version
```

2. **Set your RTSP URL**

- Open `package.json` and find the `convert` script.
- Replace the placeholder `rtsp://<YOUR_RTSP_URL_HERE>` with your RTSP URL.
- There is also a `_comment` in the JSON to guide you.

3. **Convert RTSP to HLS**

```bash
yarn convert
```

- Generates HLS files in `videos/ipcam/`.

4. **Serve HLS locally**

```bash
yarn read-server
```

- Runs HTTP server on `http://localhost:8080` with CORS enabled if needed.

5. **Expose via Cloudflare Tunnel**

- Go to Cloudflare Dashboard → Zero Trust → Tunnels → Your Tunnel → **Run Tunnel** → copy the token.
- Run tunnel:

```bash
cloudflared tunnel run --token <TOKEN>
```

6. **Check HLS server status**

- Ensure your local HLS conversion and HTTP server are running.
- Access your `.m3u8` file via the Cloudflare tunnel URL, e.g.:

```
https://<host-name>/index.m3u8
```


---

**Notes:**

- HLS files are stored in `videos/ipcam/`.
- Using `--token` is for temporary sessions; for persistent tunnels, use `config.yml` + credentials JSON.
- Make sure the Cloudflare tunnel points to the correct local HTTP server port (`8080` by default).

```


```
````
