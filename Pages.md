For using pages, you must import `Page` class
```js
import { Page } from "singlight.min.js";
```
Then create a class and extends of `Page` class
```js
class HomePage extends Page {}
```
# Template Method
`template` is a required method in every pages. In `template` you must return HTML codes as string
```js
class HomePage extends Page {
    template() {
        return "<h1>Hello, SinglightJs!</h1>";
    }
}
```

# Setup Method
`setup` is a optional method in pages. `setup` will running before loading page (no reloading)
```js
class HomePage extends Page {
    template() {
        return "<h1>Hello, SinglightJs!</h1>";
    }
    setup() {
        console.log("Hi there!");
    }
}
```

# Route Parameters
With `this.route` you can use route parameters

For example, in this route
```js
router.addRoute("/posts/{id}", PostShowPage);
```
You can access to `id` value by `this.route.id`
```js
class PostShowPage extends Page {
    template() {
        return "<h1>Post Show</h1>";
    }
    setup() {
        console.log(this.route.id);
    }
}
```