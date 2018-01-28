## 1. iOS setup {#1-ios-setup}

Installing Dependencies: Node.js, Watchman, the React Native command line interface, and Xcode.

We recommend installing Node, Yarn and Watchman using[Homebrew](http://brew.sh/). Run the following commands in a Terminal after installing Homebrew:

> brew update
>
> brew install node
>
> brew install watchman
>
> brew install yarn

Or you can install node module from the package: nodejs.org.

Node.js comes with npm, which lets you install the React Native command line interface.

Run the following command in a Terminal:

> npm install -g react-native-cli

### Xcode {#xcode}

The easiest way to install Xcode is via the[Mac App Store](https://itunes.apple.com/us/app/xcode/id497799835?mt=12). Installing Xcode will also install the iOS Simulator and all the necessary tools to build your iOS app.

Testing your React Native Installation

Use the React Native command line interface to generate a new React Native project called "AwesomeProject", then run`react-native run-ios`inside the newly created folder.

> react-native init AwesomeProject
>
> cd AwesomeProject
>
> react-native run-ios

## 2. Android setup {#2-android-setup}

Please follow the detail from:[https://facebook.github.io/react-native/docs/getting-started.html](https://facebook.github.io/react-native/docs/getting-started.html)

## 3. BeoNews setup {#3-beonews-setup}

* Go to root folder to install dependencies component into node\_modules folder: yarn install

* For iOS execute this cmd: react-native run-ios

> Notes: This cmd will trigger the default iphone 6 simulator, if you can to test on other simulator try to: react-native run-ios --simulator "iphone 7 Plus"

* For Android, you should start the simulator first and execute: react-native run-android.

> Notes: You can install Genymotion for better performance.

## 4. Config Wordpress API {#4-config-wordpress-api}

Go to file**App/Common/Constants.js**and change then URL to your Wordpress site:

const Constants = {

```
...

URL: {

    // root: 'http://beostore.io',

}
...
```

You need also install the plugins for Wordpress:

* **WP REST API**

* **Better REST API Featured Images**



