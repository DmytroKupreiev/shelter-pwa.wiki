## Installation
### Web (PWA)
1. Open the app in a supported browser (Chrome, Edge, Safari).
2. Click the "Install" button (if prompted) or manually add it to your home screen.

### Mobile (Android/iOS)
1. Build and deploy using Capacitor:
```bash
ionic build
npx cap add android   # or `ios`
npx cap open android  # or `ios`
```
2. Install via Android Studio / Xcode.

### Development Setup
```bash
git clone https://github.com/DmytroKupreiev/shelter-pwa.git
cd shelter-pwa
npm install
ionic serve  # Runs locally
```