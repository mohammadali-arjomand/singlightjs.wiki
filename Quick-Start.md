For start, import `Singlight`, `Router` and `Page`
```js
import { Singlight, Router, Page } from "singlight.min.js";
```
Creare a page
```js
class HomePage extends Page {}
```
And create a `template` method on page (it's required)
```js
class HomePage extends Page {
    template() {
        return "<h1>Hello, Singlight</h1>";
    }
}
```
You must return a html code as string in `template` method

Now create a new instance of `Router`
```js
const router = new Router();
```
And add a route by `addRoute` method
```js
router.addRoute("/", HomePage);
```
You must pass route url in first argument and a page class in second argument

Now create a new instance of `Singlight` class
```js
const app = new Singlight();
```
Set router
```js
app.router(router);
```
Set a element to mount singlight on than
```js
app.mount("#app");
```
And start your SPA!
```js
app.start();
```

Output is it
```js
import { Singlight, Router, Page } from "singlight.min.js";

class HomePage extends Page {
    template() {
        return "<h1>Hello, Singlight</h1>";
    }
}

const router = new Router();
router.addRoute("/", HomePage);

const app = new Singlight();
app.router(router);
app.mount("#app");
app.start();
```