This Page gives a rough guide how to install everything needed to contribute to RIDEN. If you have any issues, check the Troubleshooting Chapter at the end of this guide, if your problem still persists, open an Issue.

# Prerequisites

Software you might need to install if you do not have it already:

- [Node.js](https://nodejs.org/) (we recommend using [nvm](https://github.com/nvm-sh/nvm) or [fnm](https://github.com/Schniz/fnm))
- [yarn](https://yarnpkg.com/)
- [Xcode](https://apps.apple.com/us/app/xcode/id497799835?mt=12)
- [brew](https://brew.sh)
- [cocoapods](https://formulae.brew.sh/formula/cocoapods)
- [cmake](https://formulae.brew.sh/formula/cmake)

# Clone the repo and prepare dependencies

```sh
git clone git@github.com:ridenui/unraid.git
yarn install
yarn pod
```
The last step might take a few minutes, depending on when you last updated the spec repo. If it can't find packages, run `yarn pod:update` first.

# Open the project in Xcode
```sh
open ios/RIDEN.xcworkspace
```

Now you can start a build in Xcode and develop either in the Simulator or on your local device.

# Troubleshooting

Please note that we won't explain for every command / issue why it happens and what it does. We just provide quick fixes. If you want to find out more about the errors etc. you'll need to research that yourself :)

## xcerr: SDK "iphoneos" cannot be located
```sh
sudo xcode-select --switch /Applications/Xcode.app
```