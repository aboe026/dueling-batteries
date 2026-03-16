# Dueling Batteries

A Wear OS watch face showing watch and phone battery levels, weather and heart rate — packaged in [Watch Face Format](https://developer.android.com/training/wearables/wff).

This repository includes Node‑based helper scripts to **build** and **extract** Watch Face Studio project files.

## Installing

This section describes how to install the Dueling Batteries Watch Face to a Wear OS Watch.

1. Download the `.apk` file from the [Releases](https://github.com/aboe026/dueling-batteries/releases) page to your smartphone.
1. Install [Phone Battery Complication](https://play.google.com/store/apps/details?id=com.weartools.phonebattcomp&hl=en_US) on your smartphone and watch.
1. Install [Wear Installer 2](https://play.google.com/store/apps/details?id=org.freepoc.wearinstaller2&hl=en_US) on your smartphone.
1. Using the `Wear Installer 2` app, go through steps to send the `.apk` file to the watch.
1. The Dueling Batteries watch face should now show as an option as a watch face.
1. Select Dueling Batteries to be your watch face.
1. Configure the Dueling Batteries watch face to use the Phone Battery Complication to diplay the Phone battery.

## Development

The following section describes how to develop changes to the Dueling Batteries Watch Face.

---

### 📂 Project Structure

```
/  # repository root
├── build/    # generated .wfs file
├── src/      # Watch Face Studio project source files
└── scripts/  # Node/TypeScript build + extract utilities
```

---

### Requirements

- [Node.js](https://nodejs.org)
- [npm](https://www.npmjs.com/) (bundled with Node)

---

### Install Dependencies

From the repo root:

```
npm install
```

---

### 🚀 Build Workflow

From the repo root:

```
npm run build
```

This command will:

- Remove and recreate the `build/` directory.
- Zip the contents of `src/` using Node + TypeScript.
- Append the required 16‑byte validation tail (`normal_watchface`).
- Output `DuelingBatteries.wfs` into the `build/` directory.

You can then open the generated `.wfs` file in
[Watch Face Studio](https://developer.samsung.com/watch-face-studio/overview.html).

---

### 🔄 Extract Workflow

From the repo root:

```
npm run extract
```

This will:

- Verify that `build/DuelingBatteries.wfs` exists.
- Strip the 16‑byte validation tail.
- Remove and recreate the `src/` directory.
- Unzip the archive contents into `src/`.

This gives you a clean, Git‑friendly version of the project.

---

## 🔁 Round‑trip Workflow

1. **Build** → run `npm run build` to generate a `.wfs` file for Watch Face Studio.
2. **Modify** → open the `.wfs` in Watch Face Studio, make changes, save.
3. **Extract** → run `npm run extract` to sync the updated `.wfs` back into `src/`.
