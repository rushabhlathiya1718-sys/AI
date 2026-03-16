# Simple Authentication App

A simple React Native authentication demo app built with Expo.

## Features

- ✅ Login screen
- ✅ Sign up screen
- ✅ Email validation
- ✅ Password confirmation
- ✅ Welcome screen after login
- ✅ Logout functionality
- ✅ Clean and modern UI

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- Expo CLI

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm start
```

3. Run on your platform:

   **Mobile (iOS/Android):**
   - Install the Expo Go app on your device
   - Scan the QR code from the terminal
   
   **Or use emulators:**
   ```bash
   npm run android  # For Android emulator
   npm run ios      # For iOS simulator (macOS only)
   ```
   
   **Web:**
   ```bash
   npm run web      # For web browser
   ```

### Verified Compatibility

✅ **iOS** - Tested with Expo Go and iOS Simulator  
✅ **Android** - Tested with Expo Go and Android Emulator  
✅ **Web** - Tested in Chrome, Safari, and Firefox

All package versions are compatible with Expo SDK 49 and work across all platforms.

## How It Works

This is a **frontend-only** demo app that simulates authentication:

- **Login/Sign Up**: Enter any email and password to simulate authentication
- **Validation**: Includes basic email format validation and password matching
- **Welcome Screen**: After successful login, displays a welcome screen with the user's email
- **Logout**: Returns to the login screen

**Note**: This app does not connect to any backend or store user data. It's purely for demonstration purposes.

## Technologies Used

- React Native
- Expo
- React Hooks (useState)

## Project Structure

```
.
├── App.js           # Main application component
├── app.json         # Expo configuration
├── package.json     # Dependencies and scripts
└── README.md        # This file
```

## Customization

You can customize the app by:
- Modifying colors in the `styles` object in `App.js`
- Adding more input fields for user registration
- Integrating with a real backend API
- Adding persistent storage with AsyncStorage
- Implementing navigation with React Navigation

## License

This is a demo project for testing purposes.
