**Why we need to reactivity?** Because when value of reactive variables will changed, page auto refreshed

For use reactivity you must import `Reactive` class
```js
import { Reactive } from "singlight.min.js";
```

# Initial Reactive Variables
```js
const reactive = new Reactive("the value");
```

# Read or Change Value
```js
console.log(reactive.value); // Output: the value
reactive.value = "the new value"; // Page Refreshed
console.log(reactive.value); // Output: the new value
```