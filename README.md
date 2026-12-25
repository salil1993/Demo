# Demo

A React Native (0.66) demo app for a crypto wallet style UI, with tabbed navigation, Redux state and a small API client.

## Features

- Splash screen that navigates to the main app after 5 seconds
- Bottom tab navigation (react-native-router-flux) with four screens: Wallets (Home), Transactions, Stake and Settings
- Wallet home screen with a total assets card and management components
- Stake screen with a simple input form whose values are saved to the Redux store
- Redux store with redux-thunk middleware, plus an action that fetches movie data from `https://reactnative.dev/movies.json` through a small fetch-based API client
- Android and iOS native projects included

## Tech Stack

- React Native 0.66.3, React 17
- Redux, react-redux, redux-thunk, redux-persist
- react-native-router-flux
- Jest and ESLint

## Getting Started

Prerequisites: Node.js, the React Native environment for your target platform (Android Studio and/or Xcode with CocoaPods). See the [React Native environment setup guide](https://reactnative.dev/docs/environment-setup).

```bash
git clone https://github.com/salil1993/Demo.git
cd Demo
npm install

# iOS only
cd ios && pod install && cd ..

npm start          # start Metro
npm run android    # in another terminal
npm run ios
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

## Author

Salil Samdarshy - https://github.com/salil1993
