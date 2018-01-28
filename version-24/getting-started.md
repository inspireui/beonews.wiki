### **Plugins install required:**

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

### Enable Worpdress setting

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

###### 

###### Note:

**If you have not had existing Wordpress website, you can download the Wordpress package from here DOWNLOAD which is already config the plugin and demo data, similar with the BeoNews app.**

