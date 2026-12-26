WaveVeil — Dual-Photo Liquid-Glass Live Wallpaper Maker

WaveVeil is a free, open-source, zero-dependency WebGL1 web app that turns any two photos into an interactive, cursor-reactive live desktop wallpaper. Wave your cursor or click to create a realistic liquid-glass ripple that smoothly reveals the second photo underneath—with zero color filters and full original image sharpness.

🔗 Live Demo: https://<your-username>.github.io/waveveil/

Features

Exact Original Photo Fidelity: Renders your uploaded .jpg, .png, or .webp photos at full sharpness with their true original colors, saved locally in your browser via IndexedDB.

Built-In Studio Presets: Ships with three procedural dual-layer presets (Obsidian & Aurora, Noir & Solar Gold, and Ocean & Prism) so anyone can test the physics immediately.

4 Interactive Physics Modes:

Liquid Wave: Smooth fluid trail that parts the top photo as you move your cursor.

Shockwave: Click or tap to launch up to 8 simultaneous expanding circular ripples.

Reveal & Hold: Paint to uncover the hidden photo and keep it revealed until reset.

Auto-Breathe: Autonomous organic waves that animate gently when idle.

Smart Laptop Framing: Choose Cinema Fit (centered native aspect ratio framed by a deeply blurred ambient backdrop of the same photo) or Full Cover with a Vertical Focus slider.

One-Click Standalone Export: Packages your active photos and settings into a single, offline-ready waveveil-live-wallpaper.html file with zero UI clutter.

Keyboard Shortcuts:

H — Hide / Show UI

F — Toggle Fullscreen

S — Swap Top & Reveal Photos

Space — Trigger Center Shockwave

How to Set Your Exported File as a Live Desktop Wallpaper

Windows 10 / 11 (Free via Lively Wallpaper)

Windows does not natively support interactive .html files as desktop backgrounds, so you need a lightweight, open-source wallpaper engine like Lively Wallpaper to run the exported file behind your desktop icons.

Export from WaveVeil:

Open WaveVeil, click Studio, upload your Top Photo and Reveal Photo, and adjust your framing/wave settings.

Click Export and save waveveil-live-wallpaper.html in a permanent folder (e.g., Documents\Wallpapers) so it isn't accidentally deleted from Downloads.

Install the Official Lively Wallpaper:

⚠️ Warning: Avoid fake copycat apps on the Microsoft Store (such as "Live Wallpapers Free Version"). They strip out settings and lock features behind a paywall. The real Lively Wallpaper is 100% free and open-source.

Download the official Windows installer directly from livelywallpaper.net.

Run the .exe installer and launch Lively Wallpaper.

Load Your Wallpaper:

Click the + (Add Wallpaper) icon on the left sidebar of Lively Wallpaper.

Drag and drop waveveil-live-wallpaper.html into the window (or click Browse) and press OK.

Minimize your windows and wave your cursor over the empty desktop to test the reveal.

Recommended Settings (Laptops & Gaming):

Enable Mouse Reactivity: Go to Lively Settings → General → Wallpaper Input and set it to Mouse.

Save Battery & CPU: Go to Lively Settings → Performance and set Application Fullscreen and Application Focused to Pause. Your wallpaper will automatically freeze (~0% CPU/GPU usage) whenever you are gaming, watching videos, or working in other apps.

Steam Wallpaper Engine & macOS

Wallpaper Engine (Steam): Click Open Wallpaper → Open from File and select your exported waveveil-live-wallpaper.html.

macOS (Free via Plash): Install Plash from the Mac App Store, click Add Website, select your local .html file, and enable Browsing Mode to interact with your cursor.

Troubleshooting (Windows 11)

Mouse isn't reacting on the desktop: Minimize all open windows (Lively pauses desktop mouse input when another window is focused) and confirm Wallpaper Input is set to Mouse in Lively Settings.

Desktop background didn't change at all:

Right-click your empty desktop → View → ensure Show desktop icons is checked.

Press Win + R, type sysdm.cpl, hit Enter → Advanced tab → Performance Settings → check Animate controls and elements inside windows → Apply.

Open Windows Settings → Accessibility → Contrast themes and make sure it is set to None.

Restart Windows Explorer via Task Manager (Ctrl + Shift + Esc) and re-apply the wallpaper in Lively.

Built-in Lively wallpapers work, but the HTML file won't load: In Lively Settings → Wallpaper, switch the Web Browser engine between WebView2 and CefSharp.

Running Locally

No build tools, bundlers, or npm install required. Just clone the repository and open index.html in any modern browser:

git clone https://github.com/<your-username>/waveveil.git
cd waveveil


License

Released under the MIT License.
