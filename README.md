<h1 align="center">👛 Demo</h1>

<p align="center">
  <strong>A React Native demo app</strong> for a crypto wallet style UI, with tabbed navigation,
  Redux state and a small API client.
</p>

<p align="center">
  <img alt="React Native" src="https://img.shields.io/badge/React_Native-0.66.3-61DAFB?logo=react&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-17.0.2-61DAFB?logo=react&logoColor=white">
  <img alt="Redux" src="https://img.shields.io/badge/Redux-4-764ABC?logo=redux&logoColor=white">
  <img alt="Platforms" src="https://img.shields.io/badge/platforms-Android_%7C_iOS-lightgrey">
</p>

## Features

- **Splash screen** that navigates to the main app after 5 seconds.
- **Bottom tab navigation** (react-native-router-flux) with four screens: Wallets (Home), Transactions, Stake and Settings.
- **Wallet home screen** with a total assets card and management components.
- **Stake screen** with a simple input form whose values are saved to the Redux store.
- **Redux store** with redux-thunk middleware, plus an action that fetches movie data from `https://reactnative.dev/movies.json` through a small fetch-based API client.
- **Android and iOS** native projects included.

## Tech Stack

| Area | Choice |
| --- | --- |
| Framework | React Native 0.66.3, React 17 |
| State | Redux, react-redux, redux-thunk, redux-persist |
| Navigation | react-native-router-flux |
| Quality | Jest, ESLint |

## Getting Started

Prerequisites: Node.js and the React Native environment for your target platform (Android Studio and/or Xcode with CocoaPods). See the [React Native environment setup guide](https://reactnative.dev/docs/environment-setup).

1. Clone the repository and install dependencies:

   ```bash
   git clone https://github.com/salil1993/Demo.git
   cd Demo
   npm install
   ```

2. iOS only, install pods:

   ```bash
   cd ios && pod install && cd ..
   ```

3. Start Metro:

   ```bash
   npm start
   ```

4. In another terminal, run the app:

   ```bash
   npm run android   # or: npm run ios
   ```

Other scripts: `npm test` (Jest), `npm run lint` (ESLint).

## Project Structure

```
src/
  App.js, Router.js        Redux provider and tab/scene routing
  components/screens/      Welcome, Home, Transactions, Stake, Settings
  components/common/       Shared UI components
  Redux/                   Store, actions, reducers
  api/                     Fetch-based API client
  theme/                   Colors, fonts, images
assets/                    Image assets
android/, ios/             Native projects
```

---

Built by **[Salil Samdarshy](https://github.com/salil1993)**
