#### 1. Platform specific

Following this guide for more information about the folder structure to customize the component for each platform: [http:\/\/facebook.github.io\/react-native\/docs\/platform-specific-code.html\#content](http://Following%20this%20guid%20for%20more%20info%20about%20the%20folder%20structure:%20http://facebook.github.io/react-native/docs/platform-specific-code.html#content)

#### 2. Basic syntax

Every page from your app should be consider a component and following the format

```js
// import from React & React Native component
import React, {Component} from "react";
import {StatusBar} from "react-native";

// Import from other components
import PostCategory from "./PostCategory";
import StickyScrollView from "./StickyScrollView";

export default class Index extends Component {
    constructor(props) {
        super(props);
        StatusBar.setHidden(true);
    }
    render() {
        return (
            <StickyScrollView>
                <PostCategory />
            </StickyScrollView>
        );
    }
}
```

#### 

#### 3. Connect with Wordpress API

```js
/**
 * Get list of categories
 */
WordpressAPI.prototype.getCategories =  function (data) {
    var requestUrl ='';
    if (data) {
        requestUrl =  this.join(data, '&');
    }
    else {
        requestUrl = 'parent=0'
    }

    var requestUrl = this.url + '/wp-json/wp/v2/categories?' + requestUrl;

    console.log('category url: ', requestUrl);

    if (this.categories !== null)   {
        return this.categories;
    }
    return this._request(requestUrl).then(function(data)   {
        this.categories = data;
        return data;
    })
}
```

#### 

#### 4. Package.json

You can see each folder could content this find with the define:

> {
>
> "name":"@images"
>
> }

This could consider the namespace and import from other component:

> &lt;Image source={require\('@images/menubackground.png'\)} style={css.menuBg} /&gt;



