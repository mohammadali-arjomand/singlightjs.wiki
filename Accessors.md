Accessors are checker for access to routes

For use it pass a closure (arrow function) or function to 4th `addRoute` argument
```js
router.addRoute("/", HomePage, null, () => {});
```
If accessor return `true`, SinglightJs will routing user to the page, but if return `false`, user get `403 Error`

For example
```js
router.addRoute("/", HomePage, null, () => { return navigator.userAgent.includes("Chrome") ? true : false });
```
In this example, users only with chrome browser access to Home page

> **IMPORTANT** SinglightJs is a front-end framework and accessors working on front-end, so **DON'T** use SinglightJs-Accessors for high-secure things