# AR Encyclopedia

An augmented reality encyclopedia app built with Unity and Vuforia. Point your phone camera at [image targets / objects / pages] and see 3D models and information appear in the real world.

## Features

- Scan [image targets / markers] to display 3D models in AR
- [Information panels with details about each topic]
- [Audio narration / animations / quizzes]
- Works on Android devices

## Built With

- [Unity](https://unity.com/) (version: [your Unity version])
- [Vuforia Engine](https://developer.vuforia.com/) 11.4.4
- C#

### Prerequisites

- Unity [your version] with Android Build Support
- [Git LFS](https://git-lfs.com/) (required, since the Vuforia package is stored with LFS)
- A Vuforia license key from [developer.vuforia.com](https://developer.vuforia.com/)

### Setup

```bash
git lfs install
git clone https://github.com/AnuDevi-14/AR-encyclopedia.git
```

1. Open **Unity Hub** and click **Add project from disk**.
2. Select the cloned `AR-encyclopedia` folder.
3. Open the project and let Unity import the packages (the first load may take a few minutes).
4. Go to **Window → Vuforia Configuration** and paste your own license key.
5. Open the main scene in `Assets/Scenes`.

### Build for Android

1. Go to **File → Build Settings** and choose **Android**.
2. Click **Switch Platform**.
3. Connect your phone (USB debugging on) and click **Build and Run**.

## How to Use

1. Open the app and allow camera access.
2. Point the camera at [a target image / object].
3. The 3D model and information will appear.
4. [Tap / rotate / zoom to interact.]

## Project Structure

```
Assets/            Scenes, scripts, 3D models, textures, UI
Packages/          Unity and Vuforia packages
ProjectSettings/   Unity project configuration
```

## Author

**Anu Devi**
GitHub: [@AnuDevi-14](https://github.com/AnuDevi-14)

