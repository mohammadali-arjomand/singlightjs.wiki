SinglightJs has a powerful template builder. Working with this template builder is super-easy

# Variables
For show variables you must use `{{ ... }}` syntax. This variables are loaded from `this`. For example `{{ name }}` in template builder is same `this.name` in page class
```html
<h1>Hello, {{ name }}</h1>
```
> **MESSAGE** In Reactive variables you don't need to `.value` to show value

# If
For add conditions, you must use `@if` as a tag attribute
```html
<p @if="1 == 1.0">Condition is true!</p>
```
```html
<p @if="{{ age }} >= 18">Condition is true!</p>
```

# Display
Display is same if, difference is that, in if, when condition is `false`, tag will remove from DOM, but in display, tag will hidden

For add it, use `@display` like `@if`
```html
<p @display="1 == 1.0">Condition is true!</p>
```
```html
<p @display="{{ age }} >= 18">Condition is true!</p>
```

# For
For add loops, you must use `@for` as a tag attribute
```html
<ul>
    <li @for="item of items">{{ item }}</li>
</ul>
```

# Template
Template must used as a tag attribute, it's very like `this.load` helper. by using `@template` a template will load in tag inner
```html
<template id="header">
    My Header
</template>
...
<div @template="header"></div>
```

# Event
For add a event you must use `@event` as a tag attribute by `@event="EVENT-NAME:EVENT-HANDLER"` syntax
```html
<button @event="click:showAlert">Show Alert</button>
```

# Route
For add a route link you must use `@route` as a tag attribute. You have 2 methods to use `@event`
## Route URL
It's super-easy! just write url!
```html
<button @route="/posts/5/edit">Edit Post 5</button>
```

## Route Name
For this method, you must pass route name and route parameters, by `@route="_ROUTE-NAME:ROUTE-PARAM1=ROUTE-VALUE1,ROUTE-PARAM2=ROUTE-VALUE2,..."` syntax
```html
<button @route="_post.edit:id=5">Edit Post 5</button>
```

# Back
For use back, you must use `@back` as a tag attribute without value. It's like `this.back` helper
```html
<button @back>Go Back</button>
```