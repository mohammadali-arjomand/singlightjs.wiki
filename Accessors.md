Accessors are checker for access to routes

First, make a accessor via `singlighter`
```bash
node singlighter make:accessor UserAgentAccessor
```
All accessors is in `~/Scripts/Accessors`, so `UserAgentAccessor` is in `~/Scripts/Accessors/UserAgentAccessor.js`

If accessor return `true`, SinglightJs will routing user to the page, but if return `false`, user get `403 Error`

For example, i want create a accessor to check user agent, if contains `Chrome` can access and if not, get `403 Error`
```js
export default function UserAgentAccessor() {
   return navigator.userAgent.includes("Chrome");
}
```

Now i need to register accessor in route, import accessor in `~/Scripts/Router.js`
```js
import UserAgentAccessor from './Accessors/UserAgentAccessor.js';
```
Then pass accessor to route
```js
router.addRoute("/", HomePage, null, UserAgentAccessor);
```

# MultiAccessors
For using MultiAccessors, write code like this syntax
```js
router.addRoute("/", HomePage, null, () => UserAgentAccessor && IpAccessor);
```

> **IMPORTANT** SinglightJs is a front-end framework and accessors working on front-end, so **DON'T** use SinglightJs-Accessors for very important things