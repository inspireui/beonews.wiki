#### 1. Change the Wordpress URL

From App/Common/Constants.js

> const Constants = {
>
> ```
> AppName: "BeoNews",
>
> URL: {
>
>     // root: 'http://beostore.io',
>
>     root: 'http://www.lifestylenews.de'
>
> },
> ```

#### 2. Change the left menu side layout

The default menu is set with Menu scale design. If you want to change other menu layout, you should go to RootRouter.js and change the configuration from import module:

> import MenuSide from "./Views/Navigation/MenuScale";
>
> // import MenuSide from "./Views/Navigation/MenuOverlay";
>
> // import MenuSide from "./Views/Navigation/MenuSmall";
>
> // import MenuSide from "./Views/Navigation/MenuWide";

#### 3. Change the color theme

From the Colors.js file:

> const Color = {
>
> ```
> // // black and white theme
>
> main: '\#FFFFFF', // '\#1CB5B4',
>
> toolbar: '\#FFFFFF',
>
> toolbarTint: "\#1CB5B4",
>
> text: '\#333',
>
> menuCategory: "rgba\(0, 0, 0, 0.8\)",
>
> menuCategoryActive: "rgba\(255, 255, 255, 0.1\)",
>
> menuCategoryActiveText: "rgba\(255, 255, 255, 1\)",
>
> menuCategoryActiveBorder: "rgba\(255, 255, 255, 0.1\)",
>
> menuItem: "\#999999",
> ```
>
> // // color theme
>
> ```
> // main: '\#1CB5B4', //'\#7f8c8d', // '\#c0392b', // '\#8e44ad', // '\#34495e', //'\#1CB5B4',
>
> // toolbarTint: "\#1CB5B4",
>
> // toolbar: '\#FFFFFF',
>
> // text: '\#FFFFFF',
>
> //
>
> // menuCategory: "rgba\(0, 0, 0, 0.4\)",
>
> // menuCategoryActive: "rgba\(255, 255, 255, 0.1\)",
>
> // menuCategoryActiveText: "rgba\(255, 255, 255, 1\)",
>
> // menuCategoryActiveBorder: "rgba\(255, 255, 255, 0.1\)",
>
> // menuItem: "\#ccc",
> ```

#### 4. Drawer & Router

This can be used for manage the left side bar menu and route the page with Actions component from "react-native-router-flux":

* Define scene transitions in one central location without having to pass navigator objects around

* Allow you to call transitions anywhere in your code with a simple syntax \(e.g. Actions.login\({username, password}\) orActions.profile\({profile}\) or even Actions.profile\(123\) - all params will be part of this.props for given Scene component\).

```
<Drawer
      ref="drawer"
      type="static"
      tweenHandler={Drawer.tweenPresets.parallax}
      tapToClose={true}
      panCloseMask={0.2}
      openDrawerOffset={0.2}
      content={<SideMenu />}>
      <Router hideNavBar={true} dispatch={this.closeSideMenu.bind(this)} scenes={scenes} />
</Drawer>
```

#### 



