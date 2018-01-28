You can add your own language to the app from **App/Common/Languages.js**

![](/assets/Screen Shot 2017-01-08 at 5.47.18 PM.png)

And reset the default from **App/Components/RootRouter.js, **this will move to the setting config on later version

![](/assets/Screen Shot 2017-01-08 at 5.48.45 PM.png)



The the language to Right to Left support:

Change the config RTL=true like the screenshot, you need to select the Default language from the Language file.

![](/assets/Screen Shot 2017-01-27 at 11.51.55 PM.png)



You could see the RTL is loaded correctly but the datetime is not changed, let's go to Components/Custom/react-native-timeago to uncomment link this screenshot. 

![](/assets/Screen Shot 2017-01-27 at 11.52.28 PM.png)



On ios you need to change the plist like this screenshot:

![](/assets/Screen Shot 2017-01-27 at 11.55.28 PM.png)

