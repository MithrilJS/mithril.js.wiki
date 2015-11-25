**Common questions found on [Gitter](https://gitter.im/lhorie/mithril.js), the [Google Group](https://groups.google.com/forum/#!forum/mithriljs), and [StackExchange](http://stackoverflow.com/search?tab=newest&q=mithril)**
<BR>*Contributors: Please add links to gists instead of lengthy code examples*

***

1. Where can I find help learning Mithril?

  - See the [Mithril Community Page](http://lhorie.github.io/mithril/community.html). Mithril developers are very friendly people!

1. How can I add animation to my Mithril app?

  - Leo wrote an article on integrating velocity.js [here](http://lhorie.github.io/mithril-blog/velocity-animations-in-mithril.html).
  - There are community projects dealing with animation [here](./Community-Projects#animation).
  - The Recipes and Snippets page has a few suggestions [here](./Recipes-and-Snippets#animation)
  - [Animated Page Flip](http://jsfiddle.net/tinchoz49/up27xn2v/6/)
  - [CSS translate](http://jsbin.com/sewoza/5/edit?js,output)

1. How do I fix this error: `"Please ensure the DOM element exists before rendering a template into it."`
  - Try putting the script tag for the offending javascript as the last thing inside the body tag. 

1. <a name="what_is_a_top-most_component"></a>What is a top-most component?
  - A component that has no component ancestors (see [Why doesn't my component render?](#why_doesnt_my_component_render))

1. <a name="why_doesnt_my_component_render"></a>Why doesn't my component render?
  - The component view function must return a virtual element, not an array of elements:
<br>`return m("div")`
<br>~~`return [m("div")]`~~
  - Only a [top-most component](#what_is_a_top-most_component) may return an array:
<br>`App.view = function(){ return [ m("div"), m("div") ] }`

1. How do I (re)initialize all controllers in my app?
  - `m.route( m.route() )`

1. How do I unmount/unload a component?
  - [Unloading a Component](http://lhorie.github.io/mithril/mithril.component.html#unloading-components)

1. How do I make an m.route change without scrolling the page?
  - call m.route in a setTimeout with duration 0 (This is a quirk of v0.2.0)

1. Why is my view redrawn on every key press?
  - all on- events cause a redraw
  - oninput fires at each single character change in the field
  - onchange fires when the field is blurred etc. (try this) 
  - https://developer.mozilla.org/en-US/docs/Web/Events/change

1. How do I define a catch-all route (404)?
  ```
  m.route(body, '/', {
    '/': home,
    '/test': test,
    '/:other': my404component
  });
  ```

1. How do I re-initialize all controllers in my app?
  ```
  m.route(m.route())
  ```

1. What's next for Mithril?

  Check out [#802](https://github.com/lhorie/mithril.js/issues/802) for a curated list of what is being discussed/developed for future Mithril additions.