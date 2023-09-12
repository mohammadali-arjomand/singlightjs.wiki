Components are a new option in `v5.0.0`. Components in SinglightJs is like any modern JavaScript framework/library

# Create Component
For create a new component run this command
```bash
node singlighter make:component Header # or HeaderComponent
```
Components will create in `./Scripts/Components`

Function's return value, is your component
```js
export default function Header() {
    return `
        <nav>
            <h1>Application</h1>
        </nav>
    `;
}
```

# Use Component
For use component open a page and import your component
```js
import Header from "../Components/Header.js";
```
Now register your component in the page
```js
export default class HomePage extends Page {
    components = {
        Header
    }
    // ...
}
```
Then use your component as tag in template
```js
export default class HomePage extends Page {
    // ...
    template() {
        return `
            <sl-Header></sl-Header>
        `;
    }
}
```
**How to know what is component's tag?**
- `sl-` will adding to start of component's name, For example: `Header` is `<sl-Header>`
- `Component` will removing from component's name, For example: `HeaderComponentForMobile` is `<sl-HeaderForMobile>`
- component's names is not case sensitive, For example `<sl-HeaderForMobile>` is no difference from `<sl-headerformobile>`

# Props
You can pass some data to component using props. use props like HTML attributes
```html
<sl-Header title="Blog"></sl-Header>
```
Then get this data in component
```js
export default function Header() {
    return `
        <nav>
            <h1>${this.title}</h1>
        </nav>
    `;
}
```
> **NOTE** Template builder is not avalible is components

# Binding
You can bind variables to components with adding `:` before props name
```html
<sl-Header :title="this.title"></sl-Header>
```

# Slots
In slots, you can pass multiline and HTML data to components, slots are in InnerTag
```html
<sl-Header>
    <li>Home</li>
    <li>Posts</li>
    <li>Authors</li>
</sl-Header>
```
Or use Template builder
```html
<sl-Header>
    <li sl-for="navItem of this.navList">{{ navItem }}</li>
</sl-Header>
```
Then get slot in the component
```js
export default function Header() {
    return `
        <nav>
            <h1>Blog</h1>
            <ul>${this.slot}</ul>
        </nav>
    `;
}
```
And you can use more than 1 slot with `<sl-slot></sl-slot>` and `name` attribute
```html
<sl-Header>
    <sl-slot name="dropdown">
        <li>Sign in</li>
        <li>Sign up</li>
    </sl-slot>
    <li>Home</li>
    <li>Posts</li>
    <li>Authors</li>
</sl-Header>
```
Then get other slots with `name` value
```js
export default function Header() {
    return `
        <nav>
            <h1>Blog</h1>
            <ul>${this.slot}</ul>
            <hr>
            <ul class="dropdown-container">${this.dropdown}</ul>
        </nav>
    `;
}
```