## **Wordpress plugins**

You need also install following plugins for Wordpress to integrate with the mobile app

1. **JSON API: **A RESTful API for WordPress, require for the JSON API and API User

2. **JSON API User: **Extends the JSON API for RESTful user registration, authentication, password reset...

3. **WP Rest API Cache**: Enable caching for WordPress REST API and increase speed of your application.

4. **Better Rest API Featured Image**: for some reason the image is not populate correctly so that need to install this plugin to support to show the image.

5. **WordPress REST API \(Version 2\): **only require if you are using old Wordpress version below **4.7**, as the **+4.7 has Rest API build in**

Download links:

* [https://wordpress.org/plugins/json-api/](https://wordpress.org/plugins/json-api/)
* [https://wordpress.org/plugins/json-api-user/](https://wordpress.org/plugins/json-api-user/)
* [https://wordpress.org/plugins/better-rest-api-featured-images/](https://wordpress.org/plugins/better-rest-api-featured-images/)
* [https://wordpress.org/plugins/wp-rest-api-cache/](https://wordpress.org/plugins/wp-rest-api-cache/)
* [https://vi.wordpress.org/plugins/rest-api/ ](https://vi.wordpress.org/plugins/rest-api/)

## Enable Worpdress setting

1. **Permalink URL setting**: Go to Common Setting, change the URL to **Post name**, this is required for the setting otherwise some images could not loading.
2. Membership registration ![](/assets/Screen Shot 2017-05-15 at 8.33.11 AM.png)

3. Anyone post a comment

![](/assets/Screen Shot 2017-05-15 at 8.32.53 AM.png)

And from the functions.php file you need to add following code:

```js
function filter_rest_allow_anonymous_comments() {
    return true;
}
add_filter('rest_allow_anonymous_comments','filter_rest_allow_anonymous_comments');
```

**App config **

### Update Wordpress URL:

In other to integrate with your Wordpress Website, you need to change the hosting URL to your wordpress site from: **App/Common/Config.js**  
![](blob:file:///2abdf050-16d6-476b-a9e2-86dcaa21a6ff)

### Update services \(optional\):

![](/assets/Screen Shot 2017-05-29 at 10.16.44 PM.png)

* [ ] AppName: Change the appName from top navigate
* [ ] Language: the default language is English, but you can can customize your language from **Common/Languages.js** file
* [ ] Firebase: is used to stored your Client offline bookmark and further notification features.
* [ ] Facebook: use for login form, you need to create new Facebook App and Ads placement ID to show the Ads from post detail,  since version 2.4 we replace the Admob by Facebook Ads as it is support fully by Expo which more functionality.

* [ ] Google: use for login form

* [ ] CustomPages: when open the left side bar, you are able to link to the custom page from Wordpress site like Contact, About Us...for this feature you can name any content and create your own page and app.

### 



