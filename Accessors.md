Accessors are checker for access to routes

# Create Accessor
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

Now i need to register accessor in the manager, import accessor in `~/Scripts/Accessors/Manager.js`
```js
import UserAgentAccessor from './UserAgentAccessor.js';
```
Then register it
```js
export default {
    UserAgentAccessor
};
```

# Use Accessor
For using accessors, write accessor name without `Accessor` to fourth router parameter
```js
router.addRoute("/", HomePage, null, "UserAgent");
```
And you can more than 1 accessors
```js
router.addRoute("/", HomePage, null, "UserAgent,Ip,Auth");
// or
router.addRoute("/", HomePage, null, ["UserAgent", "Ip", "Auth"]);
```

> **NOTICE** The old usage method also is available
> ```js
> router.addRoute("/", HomePage, null, () => false);
> ```

> **IMPORTANT** SinglightJs is a front-end framework and accessors working on front-end, so **DON'T** use SinglightJs-Accessors for very important things