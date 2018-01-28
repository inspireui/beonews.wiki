It's easy to custom your app to match with your color theme and logo. Let have a look to the configuration.

## Demo 1: change the default black and white theme to color red theme with \#E52B1E

Uncomment the black & white theme section and active the color theme section from **App/Comon/Colors.js**

![](/assets/Screen Shot 2017-01-08 at 5.23.08 PM.png)

As the new demo theme is black & white, you need to update your top navigate to the red theme by update the file **App/Common/Constants.js**

![](/assets/Screen Shot 2017-01-08 at 5.26.44 PM.png)

And the logo:

![](/assets/Screen Shot 2017-01-08 at 5.32.42 PM.png)

Then the result is:

BEFORE: \(the default black and white theme\)

![](/assets/Simulator Screen Shot Jan 8, 2017, 5.44.52 PM.png)

AFTER: \(change to red theme\)

![](/assets/Simulator Screen Shot Jan 8, 2017, 5.33.33 PM.png)

## DEMO 2: Update category menu and video menu

You can also limit your top navigate category from the home page and the id of video from the **App/Common/Constants.js:**

![](/assets/Screen Shot 2017-01-08 at 5.36.42 PM.png)

## ![](/assets/Screen Shot 2017-01-08 at 5.42.15 PM.png)

## **DEMO 3: Add custom About page and Contact page**

The About and Contact are quite dynamic as you can compose the content from the wordpress. They will load to the app automatically without rebuilding the app. It means you can also add other "custom page" to the app like policy, privacy... The cool thing is if you are using the Visual Composer component, you can also sparse it from the Rest API and return the content to the app without impact by the ShortCode.

Wordpress page editor:

![](/assets/Screen Shot 2017-01-08 at 9.26.57 PM.png)

Mobile Custom page which is loaded from the Wordpress.

![](/assets/Simulator Screen Shot Jan 8, 2017, 9.25.05 PM.png)

## **DEMO 4: Config the Feature or Editor articles from the homepage**

When the first time loading your homepage, it could be annoy that your home page could not load fully with** Feature articles** or **Editor Choice **section. It is because you have not config the Wordpress site to match with the app.

Let add the tag **Feature** to the post content  that you would like it to show on **Feature articles** section.

Add the tag **Editor **to the post content that you would like to show it on the Editor Choice section.



You can change the tag properties of the PostFeature component if you would like to load from your custom tag and the custom layout support three kind of layout view: 

* Constants.Post.layout\_one: for one banner image slide
* Constants.Post.layout\_two: for two banner image slide
* Constants.Post.layout\_three: for three banner image slide

![](/assets/Screen Shot 2017-01-15 at 10.32.14 AM.png)

![](/assets/Screen Shot 2017-01-15 at 10.31.39 AM.png)





