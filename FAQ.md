**Common questions found on [Gitter](https://gitter.im/lhorie/mithril.js), the [Google Group](https://groups.google.com/forum/#!forum/mithriljs), and [StackExchange](http://stackoverflow.com/search?tab=newest&q=mithril)**

- Contributors: Please add links to gists instead of lengthy code examples

***

1. Where can I find help learning Mithril?

  - See the [Mithril Community Page](http://lhorie.github.io/mithril/community.html). Mithril developers are very friendly people!

1. How can I add animation to my Mithril app?

  - Leo wrote an article on integrating velocity.js [here](http://lhorie.github.io/mithril-blog/velocity-animations-in-mithril.html).
  - There are community projects dealing with animation [here](https://github.com/lhorie/mithril.js/wiki/Community-Projects-and-Snippets#animation).
  - [Animated Page Flip](http://jsfiddle.net/tinchoz49/up27xn2v/6/)
  - [CSS translate](http://jsbin.com/sewoza/5/edit?js,output)

1. How do I fix this error: `"Please ensure the DOM element exists before rendering a template into it."`
  - Try putting the script tag for the offending javascript as the last thing inside the body tag. 

1. Why doesn't my view render?
  - The view function must return a virtual element, not an array of elements:
<br>`return m("div")`
<br>~~`return [m("div")]`~~