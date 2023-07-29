SinglightJs has a simple and powerful router

For start using SinglightJs-Router import `Router` class
```js
import { Router } from "singlight.min.js";
```
And create a new instance of than
```js
const router = new Router();
```

# Add Route
It's a super-easy method! you only must pass a url and a page
```js
router.addRouter("/", HomePage);
```
You can add any routes to it
```js
router.addRouter("/", HomePage);
router.addRouter("/posts", PostsIndexPage);
```
You can use variables in routes
```js
router.addRouter("/", HomePage);
router.addRouter("/posts", PostsIndexPage);
router.addRouter("/posts/{id}", PostShowPage);
```
And you can set names for routes
```js
router.addRouter("/", HomePage, "home");
router.addRouter("/posts", PostsIndexPage, "posts.index");
router.addRouter("/posts/{id}", PostShowPage, "post.show");
```

# Set Root
If you are using urls like `http://example.com`, `https://example.com`, `https://sub.example.com`, `https://example.com:8000` or anythings like than as root, router was working ok! but if your url root is like `https://example.com/directory/nested` you get `404 Error` to every routes. For fix this error you must use `setRoot` and pass nested directory to than
```js
router.setRoot("/directory/nested");
```
> **NOTICE** `setRoot` must be before every `addRoute`

# Route Groups
When you have a many routes like `/posts`, `/posts/{id}`, `/posts/create`, `/posts/{id}/edit`, `/posts/{id}/destroy` and ... you can use Route groups

The first argument of `addRouteGroup` is the prefix and second argument is a closure (arrow function) to contains `addRoute`

```js
router.addRouteGroup("/posts", (router) => {
    router.addRoute("/", PostsIndexPage);
    router.addRoute("/{id}", PostShowPage);
    router.addRoute("/create", PostCreatePage);
    router.addRoute("/{id}/edit", PostEditPage);
    router.addRoute("/{id}/destroy", PostDestroyPage);
    return router;
});
```
> **NOTICE** you must return router after adding routes in route groups

# Custom Errors
With `addRouteError` you can create custom 404 and 403 error pages
```js
router.addRouteError(404, NotFoundPage);
router.addRouteError(403, ForbiddenPage);
```

# Server Configuration
For better working router, you must config your web server

We was create it for `Apache` and `Nginx`

### Apache
Add this code to `.htaccess` file
```xml
<IfModule mod_negotiation.c>
  Options -MultiViews
</IfModule>

<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /
  RewriteRule ^index\.html$ - [L]
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteRule . /index.html [L]
</IfModule>
```

### Nginx
Add this code to `nginx.conf` file
```nginx
location / {
  try_files $uri $uri/ /index.html;
}
```

> **NOTE** other web servers configuration will adding