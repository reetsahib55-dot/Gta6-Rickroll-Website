# Grand Theft Auto VI — Loading Screen & Prank Template

A lightweight, zero-dependency HTML/CSS/JS prank webpage disguised as a GTA VI PC Cloud & Benchmark loading screen. When a user clicks any launch button or presses a key after shader compilation reaches 100%, it triggers a fullscreen local Rickroll video with audio.

![HTML5](https://shields.io)
![CSS3](https://shields.io)
![JavaScript](https://shields.io)

---

## Live Demo

- **Netlify:** [https://netlify.app](https://netlify.app)
- **GitHub Pages:** `https://github.io`

---

## Features

- **Authentic Game Boot UI:** Full-screen character artwork background with a dark vignette and console-style HUD.
- **Simulated Shader Compilation:** Animated bottom-left loading counter (`0%` to `100%`) cycling through realistic `.fxc` shader compilation messages.
- **Instant Local Video Playback:** Uses a self-hosted `.mp4` file instead of third-party embeds to avoid ads, overlays, and branding.
- **Smart Autoplay Handling:** Triggers fullscreen video with full audio on user interaction (button click or key press once ready).
- **Zero Build Steps:** Single HTML file plus two media assets—works out of the box on GitHub Pages, Netlify, or Vercel.

---

## Project Structure

```text
rockstar-leonida-preview/
├── index.html      # Main webpage layout, styling, and loader/video logic
├── bg.jpg          # Fullscreen background artwork (1920x1080 recommended)
└── rickroll.mp4    # Local video triggered upon user interaction
```

---

## Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com
cd rockstar-leonida-preview
```

### 2. Run Locally
Simply double-click `index.html` to open it in any modern browser, or serve it with a local development server:
```bash
# Using Python
python -m http.server 8000
```

### 3. Customize
- **Background Image:** Replace `bg.jpg` with your own high-resolution image (or update `url('bg.jpg')` inside `<style>` in `index.html`).
- **Video:** Replace `rickroll.mp4` with any `.mp4` clip (keep it under **25 MB** if uploading directly via the GitHub web interface).
- **Button & HUD Text:** Edit the button labels or the `shaders` array in `index.html` to customize the loading messages.

---

## Deployment

### GitHub Pages
1. Push `index.html`, `bg.jpg`, and `rickroll.mp4` to your `main` branch.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` (`/root`), and click **Save**.

### Netlify Drop
1. Go to [https://netlify.com](https://netlify.com).
2. Drag and drop the project folder onto the upload area.

---

## Disclaimer

This project is a harmless fan-made parody created strictly for entertainment and educational purposes. *Grand Theft Auto* and *Rockstar Games* are registered trademarks of Take-Two Interactive Software, Inc.

---

## License

This project is open source and available under the [MIT License](LICENSE).

try out : https://gta6realnotfake.netlify.app/

