# ✦ Happy Birthday Nabila — Cinematic Edition

A luxury, cinematic birthday experience built on top of the original site
with **zero modifications** to the original codebase.

---

## 📁 Project Structure

```
/project-root
├── index.html          ← Updated (scripts injected at bottom, HTML untouched)
├── style.css           ← ORIGINAL, completely untouched
├── script.js           ← UPDATED · Scene 3 swipe, heart layout, Play Again
│
├── enhance.css         ← UPDATED · Scene 3 z-index fix, Play Again styles, audio glow
├── enhance.js          ← NEW · Cursor, cinematic overlay, scene enhancements
├── animation.js        ← NEW · GSAP timeline cinematic animations
├── three-scene.js      ← NEW · Three.js 3D particle background
├── audio.js            ← UPDATED · Web Audio music + HBD melody synthesiser
│
├── assets/
│   └── music.mp3       ← OPTIONAL · Background music (lihat di bawah)
│
├── img1.jpeg           ← Foto kamu (wajib ada)
├── img2.jpeg
└── ... (img3–img12)
```

---

## 🚀 Cara Menjalankan Secara Lokal

### Opsi A — VS Code Live Server (Direkomendasikan)

1. Install ekstensi **Live Server** di VS Code
2. Klik kanan `index.html` → **Open with Live Server**
3. Terbuka di `http://127.0.0.1:5500`

### Opsi B — Python HTTP Server

```bash
cd /path/to/project-root
python -m http.server 8080
# Buka: http://localhost:8080
```

### Opsi C — Node.js

```bash
npx serve .
```

> ⚠️ **Jangan buka index.html langsung** sebagai file (`file://`).
> Browser memblokir asset lokal dari origin `file://`.
> Selalu gunakan HTTP server lokal.

---

## 🖼️ Menambahkan Foto

Letakkan foto di **folder yang sama** dengan `index.html`:

```
img1.jpeg   ← wajib
img2.jpeg
img3.jpeg
...
```

Nama foto dikonfigurasi di atas `script.js`:

```js
var SLIDER_IMGS = ['img1.jpeg', 'img2.jpeg', ...];   // foto carousel scene 3
var HEART_IMGS  = ['img1.jpeg', 'img2.jpeg', ...];   // foto heart scene 4
```

---

## 🎵 Musik Latar (Opsional)

1. Buat folder `assets/` di dalam project root
2. Tambahkan file bernama **`music.mp3`**:
   ```
   /project-root/assets/music.mp3
   ```
3. Selesai — `audio.js` memuatnya otomatis

**Jika `music.mp3` tidak ditemukan**, sistem audio otomatis memainkan
**melodi Happy Birthday yang disintesis** (tidak butuh file apapun).
Pengalaman tetap terdengar indah.

---

## ✨ Semua Fitur

| Fitur | File | Catatan |
|---|---|---|
| Custom magnetic cursor | `enhance.js` + `enhance.css` | Dengan click burst particles |
| Film grain overlay | `enhance.js` + `enhance.css` | Animated 60fps grain |
| Cinematic vignette | `enhance.css` | Radial edge darkening |
| Scanlines | `enhance.css` | Subtle CRT feel |
| Ambient glow orbs | `enhance.js` | Behind start screen |
| 3D particle field | `three-scene.js` | 3000 particles, mouse parallax |
| Aurora planes | `three-scene.js` | Glowing behind everything |
| GSAP timelines | `animation.js` | All scene transitions |
| Countdown shockwave | `enhance.js` | Ring burst on 3,2,1 |
| Chromatic aberration | `enhance.js` + `enhance.css` | On countdown numbers |
| Screen shake | `enhance.css` | On countdown numbers |
| Letter stagger (GSAP) | `animation.js` | HBD letters rotate in |
| **🔧 Scene 3 fix** | `script.js` + `enhance.css` | Klik + swipe sekarang berfungsi |
| **🔧 Play Again button** | `script.js` + `enhance.css` | Restart full experience |
| **🔧 Heart photo fix** | `script.js` + `enhance.css` | Foto lebih besar, cover, tanpa gap |
| **🔧 HBD melody** | `audio.js` | Melodi Happy Birthday synthesised |
| Whoosh transitions | `audio.js` | On every scene change |
| Chime on HBD | `audio.js` | C major chord |
| Music visualiser | `audio.js` | 3px bar at bottom |
| Luxury fonts | `enhance.css` | Bebas Neue + Cormorant |
| Sparkle particles | `enhance.js` | Gold sparkles in carousel |
| Photo hover glow | `enhance.css` | Heart photos enlarge |
| GSAP breathing pulse | `animation.js` | Heart photos after reveal |
| CTA shimmer sweep | `enhance.css` | Light sweep on hover |
| Button ripple | `enhance.js` | Water ripple on every click |
| Lenis smooth scroll | `animation.js` | Mobile touch momentum |

---

## 🔧 Bug Fixes Detail

### Scene 3 — Slider Tidak Bisa Diklik
**Penyebab:** `#cinematic-overlay` dan `#three-bg` menangkap pointer events di atas kartu.
**Fix:** Enforce `z-index` + `pointer-events: all` di semua elemen interaktif Scene 3.
**Bonus:** Ditambahkan **swipe kiri/kanan** untuk mobile.

### Scene 4 — Tombol Play Again
**Fix:** Tombol "Play Again" diinjeksikan otomatis setelah heart scene muncul.
Menggunakan `restartShow()` untuk reset penuh + animasi GSAP entrance.

### Heart Photo Layout
**Penyebab:** Fill factor terlalu kecil (0.85) → foto kecil dengan gap besar.
**Fix:** Fill factor naik ke 0.95, radius hati +5%, clamp 48–100px. Foto kini `object-fit: cover` + `border-radius: 50%` langsung di `<img>`.

### Audio — Happy Birthday Melody
**Fix:** Melodi Happy Birthday disintesis via Web Audio API (triangle wave + vibrato + envelope).
Loop seamless, fade-in 3 detik, volume rendah (0.16). Aktif setelah gesture pertama user.

---

## 🎨 Design System

```css
--f-display  : 'Bebas Neue'           /* headings, labels */
--f-serif    : 'Cormorant Garamond'   /* subtitles, italic text */
--f-sans     : 'DM Sans'              /* body copy */
--gold       : #c9a84c                /* secondary accent */
```

---

## 🐛 Troubleshooting

| Problem | Solusi |
|---|---|
| Blank screen | Gunakan HTTP server, bukan `file://` |
| Foto tidak muncul | Cek nama file (case-sensitive) |
| Tidak ada suara | Klik dulu (browser autoplay policy) |
| Cursor tidak terlihat | Cek `enhance.css` sudah di-load |
| Choppy di mobile | Kurangi `PARTICLE_COUNT` di `three-scene.js` |
| Play Again tidak muncul | Pastikan `script.js` versi terbaru |

---

## 🌐 CDN Dependencies (auto-load, tanpa npm install)

- **Three.js r128** — 3D background
- **GSAP 3.12.5** — Animation timelines
- **GSAP TextPlugin** — Text animations
- **Lenis 1.0.42** — Smooth scrolling
- **Google Fonts** — Bebas Neue, Cormorant Garamond, DM Sans

---

*Made with ♥ for Nabila*

A luxury, cinematic birthday experience built on top of the original site
with **zero modifications** to the original codebase.

---

## 📁 Project Structure

```
/project-root
├── index.html          ← Updated (scripts injected at bottom, HTML untouched)
├── style.css           ← ORIGINAL, completely untouched
├── script.js           ← ORIGINAL, completely untouched
│
├── enhance.css         ← NEW · Custom cursor, grain overlay, orbs, typography
├── enhance.js          ← NEW · Cursor, cinematic overlay, scene enhancements
├── animation.js        ← NEW · GSAP timeline cinematic animations
├── three-scene.js      ← NEW · Three.js 3D particle background
├── audio.js            ← NEW · Web Audio music + synthesised SFX
│
├── assets/
│   └── music.mp3       ← OPTIONAL · Background music (see below)
│
├── img1.jpeg           ← Your photos (required)
├── img2.jpeg
└── ... (img3–img12)
```

---

## 🚀 How to Run Locally

### Option A — VS Code Live Server (Recommended)

1. Install the **Live Server** extension in VS Code
2. Right-click `index.html` → **Open with Live Server**
3. Opens at `http://127.0.0.1:5500`

### Option B — Python HTTP Server

```bash
# Python 3
cd /path/to/project-root
python -m http.server 8080
# Open: http://localhost:8080
```

### Option C — Node.js

```bash
npx serve .
# or
npx http-server -p 8080
```

> ⚠️ **Do NOT open index.html directly** as a file (`file://`).
> Browsers block local asset loading from `file://` origins.
> Always use a local HTTP server.

---

## 🖼️ Adding Your Photos

Place your photos in the **same folder** as `index.html`:

```
img1.jpeg   ← required
img2.jpeg
img3.jpeg
img4.jpeg
img5.jpeg
img6.jpeg
img7.jpeg   ← optional (for heart scene)
```

Photo names are configured at the top of `script.js`:

```js
var SLIDER_IMGS = ['img1.jpeg', 'img2.jpeg', ...];   // carousel photos
var HEART_IMGS  = ['img1.jpeg', 'img2.jpeg', ...];   // heart scene photos
```

---

## 🎵 Adding Background Music (Optional)

1. Create the `assets/` folder inside your project root
2. Add a music file named **`music.mp3`**:
   ```
   /project-root/assets/music.mp3
   ```
3. That's it — `audio.js` loads it automatically

**If `music.mp3` is not found**, the audio system falls back to a beautiful
**synthesised ambient pad** (no file needed). The experience still sounds great.

### Recommended music style
- Soft lo-fi / chillhop
- Ambient piano
- Something between 60–90 BPM works best with the beat sync

---

## ✨ New Features Added

| Feature | File | Notes |
|---|---|---|
| Custom magnetic cursor | `enhance.js` + `enhance.css` | With click burst particles |
| Film grain overlay | `enhance.js` + `enhance.css` | Animated 60fps grain |
| Cinematic vignette | `enhance.css` | Radial edge darkening |
| Scanlines | `enhance.css` | Subtle CRT feel |
| Ambient glow orbs | `enhance.js` | Behind start screen |
| 3D particle field | `three-scene.js` | 3000 particles, mouse parallax |
| Aurora planes | `three-scene.js` | Glowing behind everything |
| GSAP timelines | `animation.js` | All scene transitions |
| Countdown shockwave | `enhance.js` | Ring burst on 3,2,1 |
| Chromatic aberration | `enhance.js` + `enhance.css` | On countdown numbers |
| Screen shake | `enhance.css` | On countdown numbers |
| Letter stagger (GSAP) | `animation.js` | HBD letters rotate in |
| Heartbeat SFX | `audio.js` | Web Audio, no file |
| Whoosh transitions | `audio.js` | On every scene change |
| Chime on HBD | `audio.js` | C major chord |
| Music visualiser | `audio.js` | 3px bar at bottom |
| Luxury fonts | `enhance.css` | Bebas Neue + Cormorant |
| Sparkle particles | `enhance.js` | Gold sparkles in carousel |
| Photo hover glow | `enhance.css` | Heart photos enlarge |
| GSAP breathing pulse | `animation.js` | Heart photos after reveal |
| CTA shimmer sweep | `enhance.css` | Light sweep on hover |
| Button ripple | `enhance.js` | Water ripple on every click |
| Lenis smooth scroll | `animation.js` | Mobile touch momentum |

---

## 🎨 Design System Added

```css
/* New tokens (in enhance.css) */
--f-display  : 'Bebas Neue'           /* headings, labels */
--f-serif    : 'Cormorant Garamond'   /* subtitles, italic text */
--f-sans     : 'DM Sans'              /* body copy */
--gold       : #c9a84c                /* secondary accent */
--gold-60    : rgba(201,168,76,.60)
--gold-30    : rgba(201,168,76,.30)
```

---

## 🔧 Customisation

### Change the name
In `index.html`, update the scene 2 name div:
```html
<div id="s2-name" class="hbd-name" data-dir="scale">✦ nabila ✦</div>
```

### Change accent colour
In `style.css` (original), update:
```css
--acc: #ff2d9b;
```

### Adjust particle count
In `three-scene.js`:
```js
const PARTICLE_COUNT = 3000;   // reduce to 1500 for weaker devices
```

### Disable Three.js (performance)
Simply remove this line from `index.html`:
```html
<script src="three-scene.js"></script>
```

### Disable audio
Remove from `index.html`:
```html
<script src="audio.js"></script>
```

---

## 🐛 Troubleshooting

| Problem | Solution |
|---|---|
| Blank screen | Use a local HTTP server, not `file://` |
| Photos not showing | Check filenames match exactly (case-sensitive) |
| No sound | Click anywhere first (browser autoplay policy) |
| Cursor invisible | Check `enhance.css` is loaded |
| Choppy on mobile | Reduce `PARTICLE_COUNT` in `three-scene.js` |
| Console errors about Three.js | CDN may be blocked — check network |

---

## 🌐 CDN Dependencies (auto-loaded, no install needed)

- **Three.js r128** — 3D background
- **GSAP 3.12.5** — Animation timelines
- **GSAP TextPlugin** — Text animations
- **Lenis 1.0.42** — Smooth scrolling
- **Google Fonts** — Bebas Neue, Cormorant Garamond, DM Sans

All load from CDN automatically. No `npm install` required.

---

*Made with ♥ for Nabila*
