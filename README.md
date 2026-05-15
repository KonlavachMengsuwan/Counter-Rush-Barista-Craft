# Counter Rush: Barista Craft
A cute 2D barista clicking game where you craft drinks behind the cafe counter, serve guests fast, and chase tips during the rush.
<img width="1411" height="992" alt="image" src="https://github.com/user-attachments/assets/875c2d0e-7c40-4338-a15a-3a6fec60a282" />
<img width="1234" height="770" alt="image" src="https://github.com/user-attachments/assets/a1cea2c5-781e-4275-a461-192c6003da99" />

## Download

### Windows

Download the Windows installer from the GitHub Releases page:

**Counter Rush Barista Craft Setup 1.0.0.exe**

If you are uploading this project to GitHub, the recommended way to share the installer is:

1. Go to your repository on GitHub.
2. Open **Releases**.
3. Click **Draft a new release**.
4. Upload `release/Counter Rush Barista Craft Setup 1.0.0.exe`.
5. Publish the release.

Windows may show a SmartScreen warning because this is an unsigned indie app. Click **More info** and **Run anyway** if you trust the file.

### macOS

macOS builds need to be created on a Mac:

```bash
npm install
npm run dist:mac
```

The `.dmg` and `.zip` files will appear in `release/`.

## About The Game
<img width="1077" height="607" alt="image" src="https://github.com/user-attachments/assets/5cbe324d-d255-4d71-ad79-bd6234cd4cc4" />

You play from the barista's point of view. Customers arrive with drink orders, colleagues handle the money, and you focus on making drinks correctly.

The main loop is simple:

1. Select an order.
2. Click ingredients and tools in the correct order.
3. Hold timed tools like espresso, steaming, whisking, blending, chopping, and shaking.
4. Serve correct drinks quickly for score and tips.
5. If you make a mistake, throw the drink away and remake it.

## Features
<img width="2552" height="1353" alt="image" src="https://github.com/user-attachments/assets/4472a2f9-5fcf-44fb-9165-5c15feaf8e40" />

- Cute cartoon cafe counter UI
- Strict recipe mode with wrong-step ruined drinks
- Busy order queue with continuously arriving guests
- 48 drink recipes across multiple categories
- Cafe & More, Matcha & Tea, Signature Drinks, Frappe, and Smoothies
- Vegan milk options marked clearly
- Hold-click tool actions with progress meters
- Freestyle Mode for wild Barista Choice drinks
- Cafe Menu overlay with drinks and ingredients
- 8-bit generated background music toggle
- Score, tips, combo streaks, time pressure, and customer reactions
- 5 day progression plus Endless Mode
- Local storage for best score and progress
- No backend required
- Playable as a browser app or packaged desktop app

## Game Modes

### Day Mode

Play through 5 cafe shifts:

- Day 1: Training Shift
- Day 2: Busy Morning
- Day 3: Afternoon Rush
- Day 4: Signature Menu
- Day 5: Weekend Chaos

### Endless Mode

Orders keep coming and difficulty rises over time.

### Freestyle Mode

Guests arrive with no idea what they want. Make any drink combination you like, even chaotic ones, and serve it as Barista Choice.

## Run Locally

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL shown in your terminal, usually:

```text
http://127.0.0.1:5173/
```

## Build Web Version

```bash
npm run build
```

The static web build will be created in `dist/`.

## Build Desktop Installers

### Windows Installer

Run on Windows:

```bash
npm run dist:win
```

The installer will be created in `release/`.

### macOS Installer

Run on macOS:

```bash
npm run dist:mac
```

The macOS `.dmg` and `.zip` builds will be created in `release/`.

### Unpacked Desktop Build

For quick local packaging tests:

```bash
npm run desktop:pack
```

## Tech Stack

- React
- TypeScript
- Vite
- CSS
- Electron
- electron-builder

## Project Structure

```text
src/
  components/
  data/
  types/
  utils/
electron/
  main.cjs
scripts/
  package-desktop.cjs
```

## Notes For Sharing

The game runs fully offline after installation. No account, server, payment system, or network connection is required.

For GitHub, it is usually better to upload installer files to **GitHub Releases** instead of committing large `.exe`, `.dmg`, or `.zip` files directly to the repository.

## License

Add your preferred license here before publishing.
