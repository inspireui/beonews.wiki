1. [ ] You need to setup OneSignal account to support pushnotification \([https://onesignal.com](https://onesignal.com/\)\)
2. [ ] Install Wordpress plugin to support push notification after publish a post: [https://vi.wordpress.org/plugins/onesignal-free-web-push-notifications/](https://vi.wordpress.org/plugins/onesignal-free-web-push-notifications/)

3. [ ] IOs Config:

> Login to Onesignal, create a new app, go to app setting Config the Apple IOS:
>
> ![](/assets/Screen Shot 2017-02-25 at 12.41.29 AM.png)
>
> * Click Confige to open the popup config, follow the guide "[https://documentation.onesignal.com/docs/generate-an-ios-push-certificate](https://documentation.onesignal.com/docs/generate-an-ios-push-certificate)" to generate the certificate and upload to the site.  
>   ![](/assets/Screen Shot 2017-02-26 at 10.04.01 AM.png)+ Select Tab "Keys & Id" to get the OneSignal app id, and open BeoNews project, go to **ios/beoNews/AppDelegate.m **and replace the App Id by your One Signal App Id:  
>   self.oneSignal = \[\[RCTOneSignal alloc\] initWithLaunchOptions:launchOptions appId:@**YOUR-APP**_**-**_**ID**"\];

1. [ ] Android config:
   + Follow the same way with iOS  
   ![](/assets/Screen Shot 2017-02-26 at 10.16.58 AM.png)+ Select Tab "Keys & Id" to get the OneSignal app id, Go to android/app/build.grade and change the APP\_ID & GOOGLE PROJECT NUMBER:  
   **manifestPlaceholders = \[onesignal\_app**_**id: "APP\_ID**_**", onesignal\_google\_project**_**number: "PROJECT\_NUMBER**_**"\]**

2. [ ] NOTE: The download package has already configure all the setting for you, but you need to replace the APP\_ID to integrate with your OneSignal account. You can also refer detail document here for setting up - [https://github.com/geektimecoil/react-native-onesignal](https://github.com/geektimecoil/react-native-onesignal) 
3. [ ] Install Wordpress plugin, go to Configuration and fill in the APP ID, REST API Key, and your subdomain.
   ![](/assets/Screen Shot 2017-02-26 at 10.24.50 AM.png)The default setting for the plugin "Automatically send a push notification when I create a post from the WordPress editor" is turn on, it's mean whenever you publish the post item, it will send notification auto to your user mobiles.

4. [ ] You can also send the push notification manually through the OneSignal admin. 



