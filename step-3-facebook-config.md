## Download Facebook SDK

### **Note**: For this step on iOS, it's important to [d_ownload the SDK_](https://origincache.facebook.com/developers/resources/?id=facebook-ios-sdk-current.zip)_ and unzip the archive to ~/Documents/FacebookSDK_

The app provides the access to Facebook login, sharing, graph requests, app events...so you need to config your facebook developer app to change the facebookAppId. Please following carefully the quick start guide below to pick up the **FacebookAppId** & **FacebookDisplayName. **

* [ ] Create your Facebook App: from [https://developers.facebook.com/apps/](https://developers.facebook.com/apps/)  
  Note: it's important setting for the login permission and make public for the app:  
  ![](/assets/Screen Shot 2017-01-08 at 4.22.16 PM.png)

* [ ] [Quickstart guide for IOS](https://developers.facebook.com/quickstarts/?platform=ios) - follow the guide to get the FB appID  
  You can also change the **FacebookAppID, CFBundleURLSchemes & FacebookDisplayName **from Info.plist.  
  Update **Bundle ID **to match with your project is important, otherwise your app will be crash.  
  ![](/assets/Screenshot at Jan 08 16-38-49.png)

* [ ] [Quickstart guide for Android](https://developers.facebook.com/quickstarts/?platform=android) - follow the guide to get the FB appID  
  Note: You can also change the **app\_name, fb\_app\_id & fb\_login\_protocol\_scheme** from: _android/app/src/main/res/values/strings.xml          
  _![](/assets/Screen Shot 2017-01-08 at 4.34.52 PM.png)

* [ ] Any more detail info please go to the library here to get more issues and config: [https://github.com/facebook/react-native-fbsdk](https://github.com/facebook/react-native-fbsdk)



