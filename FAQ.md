**Common questions found on [Gitter](https://gitter.im/mithriljs/mithril.js), [Google Groups](https://groups.google.com/forum/#!forum/mithriljs), and [Stack Exchange](http://stackoverflow.com/search?tab=newest&q=mithril)**<br>
*Contributors: Please link to gists, JSFiddles, etc. instead of providing longer code examples.*

***

### Where can I find help learning Mithril?

See the [Mithril Community Page](http://mithril.js.org/community.html). We are all very friendly people!

### How can I add animation to my Mithril app?

- Leo wrote an article on integrating velocity.js [here](http://lhorie.github.io/mithril-blog/velocity-animations-in-mithril.html).
- There are several community projects dealing with animation [here](./Community-Projects#animation).
- The Recipes and Snippets page has a few suggestions [here](./Recipes-and-Snippets#animation).
- [Animated Page Flip](http://jsfiddle.net/tinchoz49/up27xn2v/6/)
- [CSS translate](http://jsbin.com/sewoza/5/edit?js,output)

### How do I fix this error: `"Please ensure the DOM element exists before rendering a template into it."`

Try putting the script tag for the offending JavaScript as the last thing inside the body tag or loading it on page load.

```html
<!-- Option 1 -->
<div id="app"></div>
<script>
m.mount(document.getElementById("app"), App)
</script>

<!-- Option 2 -->
<script>
window.onload = function () {
  m.mount(document.getElementById("app"), App)
}

document.addEventListener("DOMReady", function () {
  m.mount(document.getElementById("app"), App)
})

// etc.
</script>
<div id="app"></div>
```

### <a name="what_is_a_top-most_component"></a>What is a top-most component?

A component that has no component ancestors (see [Why doesn't my component render?](#why-doesnt-my-component-render)).

### <a name="why_doesnt_my_component_render"></a>Why doesn't my component render?

1. The component view function must return a virtual element, not an array of elements.

  ```js
  // This works
  Component.view = function () {
    return m("div")
  }

  // This doesn't
  Component.view = function () {
    return [m("div")]
  }
  ```

2. Only a [top-most component](#what-is-a-top-most-component) may return an array.

  ```js
  App.view = function () {
    return [m("div"), m("div")]
  }

  // This works
  m.render(document.getElementById("body"), m.component(App))
  m.render(document.getElementById("body"), m("div", [
    m.component(App)
  ]))

  // This doesn't
  m.render(document.getElementById("body"), {
    view: function () {
      return m.component(App)
    }
  })
  ```

### How do I (re)initialize all controllers in my app?

```js
m.route(m.route())
```

### How do I unmount/unload a component?

See [Unloading a Component](http://mithril.js.org/mithril.component.html#unloading-components).

### How do I make an m.route change without scrolling the page?

Call m.route in a setTimeout with duration 0. (This is a quirk of v0.2.0)

### Why is my view redrawn on every key press?

- All on-events cause a redraw.
- `oninput` fires at each single character change in the field.
- `onchange` fires when the field is blurred, etc. (try this) 
- [See the MDN `change` event documentation](https://developer.mozilla.org/en-US/docs/Web/Events/change)

### How do I define a catch-all route (404)?

```
m.route(body, '/', {
  '/': home,
  '/test': test,
  '/:...other': my404component
});
```

### What's next for Mithril?

Check out [#1090](https://github.com/lhorie/mithril.js/issues/1090) for a curated list of what is being discussed/developed for future Mithril additions.