## Create controller
You can create Controllers as a Arrow function
```js
import { Singlight } from "https://unpkg.com/@mohammadali-arjomand/singlightjs@3.0.0/scripts/singlight.min.js";

class MyApp extends Singlight {
    home = "homeRoute";
    routes = {
        homeRoute: {
            url: "code/:code:",
            controller: () => {}
        },
    };
}
new MyApp().mount("#app");
```
or create as a function
```js
import { Singlight } from "https://unpkg.com/@mohammadali-arjomand/singlightjs@3.0.0/scripts/singlight.min.js";

class MyApp extends Singlight {
    home = "homeRoute";
    routes = {
        homeRoute: {
            url: "code/:code:",
            controller: homeController
        },
    };
}

function homeController() {}

new MyApp().mount("#app");
```
But best method is create a method in your class
```js
import { Singlight } from "https://unpkg.com/@mohammadali-arjomand/singlightjs@3.0.0/scripts/singlight.min.js";

class MyApp extends Singlight {
    home = "homeRoute";
    routes = {
        homeRoute: {
            url: "code/:code:",
            controller: homeController
        },
    };
    homeController() {}
}

new MyApp().mount("#app");
```
## Return
You should return a string in your controllers. your returned text show in your page
```js
import { Singlight } from "https://unpkg.com/@mohammadali-arjomand/singlightjs@3.0.0/scripts/singlight.min.js";

class MyApp extends Singlight {
    home = "homeRoute";
    routes = {
        homeRoute: {
            url: "code/:code:",
            controller: homeController
        },
    };
    homeController() {
        return "Hello World";
    }
}

new MyApp().mount("#app");
```
And you can use `template` helper to return a template
```js
import { Singlight, template } from "https://unpkg.com/@mohammadali-arjomand/singlightjs@3.0.0/scripts/singlight.min.js";

class MyApp extends Singlight {
    home = "homeRoute";
    routes = {
        homeRoute: {
            url: "code/:code:",
            controller: homeController
        },
    };
    homeController() {
        return template("myTemplate");
    }
}

new MyApp().mount("#app");
```
[Go to Templates]()