# QR & Barcode Scanner

A simple website that uses your phone (or laptop) camera to scan QR codes and barcodes and shows the decoded content.

## How to use

Browsers only allow camera access on **secure contexts**: `https://` or `localhost` (or opening the file directly). Plain `http://YOUR_IP` from another device will **not** allow the camera.

1. **Serve the website:**
   - **For network access (e.g. open on your phone):** Use HTTPS so the camera works:
     ```bash
     npm install && npm run serve:https
     ```
     Or: `npx local-web-server --https --port 3000`
     Then on your phone open **https://YOUR_COMPUTER_IP:3000** (e.g. `https://192.168.1.5:3000`). Accept the browser’s “unsafe” / certificate warning so the camera can start.
   - **On this computer only:** You can use HTTP with localhost:
     ```bash
     npx serve .
     ```
     Open `http://localhost:3000`.
   - **Option C:** Deploy `index.html` to a host with HTTPS (Netlify, Vercel, GitHub Pages, etc.).

2. **On the page:** Tap **Start Scan**, allow camera access when prompted, then point the camera at a QR code or barcode.

3. The decoded text appears in the **Scanned content** box (and the format, e.g. QR_CODE, EAN_13).

## Notes

- On phones, use **HTTPS** or the camera may be blocked (except for `localhost`).
- For testing on a computer, open the same URL on your phone or use your laptop’s webcam.
