For start coding first create `index.html` file:
```html
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>SinglightJs</title>
</head>
<body>

</body>
</html>
```
and add a dynamic element for SinglightJs in your page
```html
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>SinglightJs</title>
</head>
<body>
    <div id="app"></div>
</body>
</html>
```
Now create your `app.js` and mount on dynamic element
```js
import { Singlight } from "https://unpkg.com/@mohammadali-arjomand/singlightjs@3.0.0/scripts/singlight.min.js";

class MyApp extends Singlight {

}
new MyApp().mount("#app");
```
and create your first route and set it as home
```js
import { Singlight } from "https://unpkg.com/@mohammadali-arjomand/singlightjs@3.0.0/scripts/singlight.min.js";

class MyApp extends Singlight {
    home = "homeRoute";
    routes = {
        homeRoute: {
            url: "",
        }
    }
}
new MyApp().mount("#app");
```
create a Controller and set as `homeRoute` controller
```js
import { Singlight } from "https://unpkg.com/@mohammadali-arjomand/singlightjs@3.0.0/scripts/singlight.min.js";

class MyApp extends Singlight {
    home = "homeRoute";
    routes = {
        homeRoute: {
            url: "",
            controller: this.homeController
        }
    };
    homeController () {
        
    }
}
new MyApp().mount("#app");
```
and return a text to show in your page
```js
import { Singlight } from "https://unpkg.com/@mohammadali-arjomand/singlightjs@3.0.0/scripts/singlight.min.js";

class MyApp extends Singlight {
    home = "homeRoute";
    routes = {
        homeRoute: {
            url: "",
            controller: this.homeController
        }
    };
    homeController () {
        return "Hello World";
    }
}
new MyApp().mount("#app");
```
Now, import `app.js` in `index.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>SinglightJs</title>
</head>
<body>
    <div id="app"></div>

    <script type="module" src="./scripts/app.js"></script>
</body>
</html>
```
[Go Routes >](https://github.com/mohammadali-arjomand/singlightjs/wiki/Routes)