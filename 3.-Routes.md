Find your routes
```js
import { Singlight } from "https://unpkg.com/@mohammadali-arjomand/singlightjs@3.0.0/scripts/singlight.min.js";

class MyApp extends Singlight {
    routes = {
        // Your routes is here
    };
}
new MyApp().mount("#app");
```
For create routes, you should make a object in `routes` property like it
```js
import { Singlight } from "https://unpkg.com/@mohammadali-arjomand/singlightjs@3.0.0/scripts/singlight.min.js";

class MyApp extends Singlight {
    routes = {
        firstRoute: {
            // Your route details
        }
    };
}
new MyApp().mount("#app");
```
And set `url` and `controller` in nested object
```js
import { Singlight } from "https://unpkg.com/@mohammadali-arjomand/singlightjs@3.0.0/scripts/singlight.min.js";

class MyApp extends Singlight {
    routes = {
        firstRoute: {
            url: "",
            controller: () => {}
        }
    };
}
new MyApp().mount("#app");
```
You can set a route as home. it's load after load your `index.html`
```js
import { Singlight } from "https://unpkg.com/@mohammadali-arjomand/singlightjs@3.0.0/scripts/singlight.min.js";

class MyApp extends Singlight {
    home = "firstRoute";
    routes = {
        firstRoute: {
            url: "",
            controller: () => {}
        }
    };
}
new MyApp().mount("#app");
```
And you can create several routes
```js
import { Singlight } from "https://unpkg.com/@mohammadali-arjomand/singlightjs@3.0.0/scripts/singlight.min.js";

class MyApp extends Singlight {
    home = "firstRoute";
    routes = {
        firstRoute: {
            url: "",
            controller: () => {}
        },
        secondRoute: {
            url: "second/",
            controller: () => {}
        },
        thirdRoute: {
            url: "third/",
            controller: () => {}
        }
    };
}
new MyApp().mount("#app");
```
You can use variables in route url. for this use `:VAR_NAME:` syntax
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
[Go Controllers >](https://github.com/mohammadali-arjomand/singlightjs/wiki/Controllers)