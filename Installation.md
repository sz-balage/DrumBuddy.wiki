# ⚙️ Installation Guide

DrumBuddy is available for **Windows**, **Linux**, and **macOS**.

---

## 🪟 Windows
1. Download `DrumBuddy-win-x64.zip` from [Releases](https://github.com/sz-balage/DrumBuddy/releases).
2. Unzip the archive.
3. Run `DrumBuddy.Desktop.exe`.
4. If Windows Defender blocks it, click **“More Info → Run Anyway.”**

---

## 🐧 Linux
1. Download the latest `DrumBuddy-linux-x64.zip` from [Releases](https://github.com/baluka1118/DrumBuddy/releases)
2. Unzip it
3. Navigate into the unzipped folder, and make the executable runnable:
   ```bash
   cd linux-x64
   chmod +x DrumBuddy.Desktop
4. Now you can run the app via terminal or file manager

---

## 🍎 macOS 
For the time being, due to a lack of a paid developer certificate, you can only run DrumBuddy on macOS by manually signing it yourself.
### Silicon 
1. Download the latest `DrumBuddy-osx-arm64.dmg` from [Releases](https://github.com/baluka1118/DrumBuddy/releases)
2. Run the disk image and drag the app to the Applications folder
3. Open up the terminal, and navigate to your Applications folder
4. Execute the following commands:
   ```bash
   sudo xattr -cr DrumBuddy.app
   sudo xattr -rd com.apple.quarantine DrumBuddy.app
   sudo codesign --force --deep --sign - DrumBuddy.app
5. Now you can run the app
The app will ask for your permission to access the documents folder, in order to store exported app related data.
### Intel
Use the same commands as above, but with the DrumBuddy-osx-x64.dmg build.