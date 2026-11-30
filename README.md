# OpenSA2 iOS Build

Native iPhone and iPad build project for Sonic Adventure 2, based on the experimental [OpenSA2 iOS port](https://github.com/xBusse/OpenSA2-ios/tree/ios-port). It uses static recompilation of the 2012 PC version and renders with Metal.

## Build and install

Follow the [upstream iOS build guide](https://github.com/xBusse/OpenSA2-ios/blob/7a01ab88c383475d8eb3fc52a7185daa92ec10a3/docs/ios.md) using your own unmodified Steam copy. Use a separate private repository for the Steam executable and build artifacts. The supplied GameCube disc format is outside the port's supported inputs.

Sideload the resulting IPA, then import and verify your Steam game folder in the app. The public project contains setup information and upstream references.
