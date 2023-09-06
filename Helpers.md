In pages by `this` or `super` you can access to many helpers

# Redirect
This helper redirect user to a url
```js
class HomePage extends Page {
    setup() {
        this.redirect("/posts");
    }
}
```

# Back
This helper redirect back user
```js
class HomePage extends Page {
    setup() {
        this.back();
    }
}
```

# URL
This helper create a url from route name and than parameters
```js
class HomePage extends Page {
    setup() {
        console.log(this.url("post.show", { id: 5 }));
    }
}
```

# Load
This helper load a template from DOM

For example, if you want set this HTML code as `template`
```html
<h1>Hello, SinglightJs</h1>
```
Classic method is write it as plain text in `template`
```js
class HomePage extends Page {
    template() {
        return "<h1>Hello, SinglightJs</h1>";
    }
}
```
But modern method is write it as HTML to DOM and load it by id with `load` helper
```html
<template id="home">
    <h1>Hello, SinglightJs</h1>
</template>
```
```js
class HomePage extends Page {
    template() {
        return this.load("home");
    }
}
```

# Refresh
This helper refresh the page, like when value of Reactive variable will changed
```js
class HomePage extends Page {
    setup() {
        this.refresh();
    }
}
```
When you refresh the page, `setup` don't run agian

# Title
This helper will change document title
```js
class HomePage extends Page {
    setup() {
        this.title("Welcome to Home Page");
    }
}
```

# Elementor
By this helper you can create HTML codes in JavaScript

You must create a `object` and pass it to `this.elementor`
```js
class HomePage extends Page {
    template() {
        return this.elementor({});
    }
}
```
`name` property is the name of tag
```js
this.elementor({
    name: "div"
});
```
This code created `<div></div>`

`attributes` property is attributes of tag
```js
this.elementor({
    name: "div",
    attributes: {
        class: "container",
        align: "center"
    }
});
```
This code created `<div class="container" align="center"></div>`

`children` property is children of tag
```js
this.elementor({
    name: "div",
    attributes: {
        class: "container",
        align: "center"
    },
    children: [
        {
            name: "p"
        }
    ]
});
```
This code created `<div class="container" align="center"><p></p></div>`

`text` is the plain text of the tag
```js
this.elementor({
    name: "div",
    attributes: {
        class: "container",
        align: "center"
    },
    children: [
        {
            name: "p",
            text: "Hi there!"
        }
    ]
});
```
This code created `<div class="container" align="center"><p>Hi there!</p></div>`

**IMPORTANT** `elementor` will return a Element, for convert to plain text you must use `outerHTML` or `innerHTML` properties
```js
class HomePage extends Page {
    template() {
        return this.elementor({
            name: "div",
            attributes: {
                class: "container",
                align: "center"
            },
            children: [
                {
                    name: "p",
                    text: "Hi there!"
                }
            ]
        }).outerHTML;
    }
}
```

# Style
`this.style` will add (or change) a `<link ... />` code into your `<head></head>` tag
```js
this.style("HomeStyle");
```
This ↑↑↑ code in JavaScript will creating this ↓↓↓ code in HTML
```html
<link rel="stylesheet" href="./Styles/HomeStyle.css" />
```

> **NOTE** If you have any `<link/>` tag in your HTML codes, will replaced by `this.style` helper 

# Token
This helper is a simple token manager, it's working with `localStorage` and has 4 method to working

## Set
For set (or override) a token you, must use `this.token.set`
```js
class HomePage extends Page {
    setup() {
        this.token.set("NEW_API_TOKEN");
    }
}
```

## Get
For read and get token, you must use `this.token.get`
```js
class HomePage extends Page {
    setup() {
        console.log(this.token.get());
    }
}
```

## Check
For check to token is exists or not, you must use `this.token.check`
```js
class HomePage extends Page {
    setup() {
        console.log(this.token.check() ? "Is Exists" : "Isn't Exists");
    }
}
```

## Remove
For remove token, you must use `this.token.remove`
```js
class HomePage extends Page {
    setup() {
        this.token.remove();
    }
}
```