**Links to Mithril component examples.**

*Note: Some of these code samples were developed with the old module pattern (pre 0.2.0). It shouldn't be difficult to convert them to the current component architecture*

**If you can't find what you're looking for here, try looking in [Recipes and Snippets](Recipes-and-Snippets).**

***

## Table of Contents

- [Collections](#collections)
- [Cross Component Communication](#communication)
- [Examples](#examples)
  - [Modals](#modals)
  - [Select](#select)
  - [Radio Buttons](#radio)
  - [Infinite Scroll](#infinite-scroll)
  - [Content Sliders](#content-sliders) and Page Flips
  - [Data](#data) - sort, search, filter
  - [Search Box](#search) - in-page & site
  - [Tooltips](#tooltips)
  - [Twitter](#twitter)
  - [Misc](#misc)

## Collections

- [mithril-elements](https://github.com/philtoms/mithril-starter-kit) by Phil Toms, a Starter kit for building apps with Mithril custom element types with [demo](http://philtoms.github.io/mithril-starter-kit), uses an older version of Mithril, includes Accordion, Jumbotron, Tabset/Tabs, Modal, Use of Occlusion Scroller
- [mithril-components](https://github.com/eddyystop/mithril-components) - a library of components, mixins and patterns.
- [mithril-bootstrap](https://github.com/ng-vu/mithril-bootstrap) - a lot of work has been done porting bootstrap to Mithril but the project is still in development.
- [Polythene](http://polythene.js.org/) - Polymer inspired modular implementation of Material Design
- [mithril-mdl](https://github.com/PaulAvery/node-mithril-mdl) - Material Design Lite components
- [mui](https://github.com/winterland1989/mui) - A very very simple ui library collection
- [Construct-UI](https://vrimar.github.io/construct-ui/) - A UI library

## Communication

- [Child to child communication](http://jsbin.com/fehiqu/edit?js,output) in CoffeeScript.
- See this [Stack Overflow answer](http://stackoverflow.com/questions/33425274/forcing-a-component-to-redraw-from-a-different-component-in-mithril-js/33425952#33425952).

## Examples

### Modals

- [Basic modal/popup/dialog](http://jsbin.com/bajimi/edit?css,js,output)
- [mithril-modal](https://github.com/HumanDesign/mithril-modal) from Human Design
- [Modal dialog component](http://jsbin.com/besicu/1/edit?html,js,output)
- [Bootstrap Modal](http://jsbin.com/fatupozopa/12/edit?html,css,js,output)
- [mithril-modal](https://github.com/llambda/mithril-modal) - common.js with inline styles

### Select

- [Select](http://jsbin.com/yoqiwu/edit?html,js,output)
- [simple select component](https://github.com/lhorie/mithril.js/issues/81) - a simple component that wraps around 

### Radio

- [Radio Buttons example](http://jsfiddle.net/andrewbrown/mqznjdv0/)  

### Checkbox

- [Mithril Styled Checkbox](https://github.com/arabyalhomsi/mithril-checkbox)

### Infinite Scroll

- [Infinite Scroll](https://github.com/ArthurClemens/mithril-infinite) - Infinite scroll for Mithril by Arthur Clemens
- [Scroll Occlusion plugin](https://gist.github.com/barneycarroll/f4b4b37e5151a76debdb)
- [A scroll-occluded bootstrap media-list example](https://github.com/konsumer/mithril-occluded-media-list) - see the [DEMO](http://konsumer.github.io/mithril-occluded-media-list)
- [Infinite Scroll](http://jsfiddle.net/7JNUy/1/)

### Data

- [Treebeard - A hierarchical data renderer](http://caneruguz.github.io/treebeard/demo/index.html) - sort, search, filter data

### Content Sliders
- [Mithril Slider](https://github.com/ArthurClemens/mithril-slider) - Content slider for Mithril
- [Mithril Page Slider](https://github.com/ArthurClemens/mithril-page-slider) - Page slider for Mithril
- [Page Slider example](http://jsfiddle.net/tinchoz49/ckounhoz/) - uses mithril-transition and pure CSS
- [Animated Page Flip](http://jsfiddle.net/tinchoz49/up27xn2v/6/) - with velocity.js

### Search

- [Search page text](http://jsfiddle.net/barney/s2ktuh6L/) - highlights found text as you type
- [Search Github for repository](http://codepen.io/ericponto/pen/mJEyPL) - uses (Reactive) RxJS Observables + auto-complete
- [Incremental Search](http://jsfiddle.net/mindeavor/rpxwedje/)

### Tooltips

- [Basic tooltip](https://gist.github.com/StephanHoyer/640fa4cb29eaa9d45b78) - always appears below
- [Tooltips](http://jsfiddle.net/up27xn2v/8/)

### Twitter

- Post to Twitter in [JavaScript](http://jsbin.com/zeselo/edit?js,output) or [CoffeeScript](http://jsbin.com/mihuja/edit?js,output).

### Misc

- [sm-table](https://github.com/pinguxx/sm-table) -- semantic-ui data table widget with optional [pagination](https://github.com/pinguxx/sm-pagination)
- [Nested Components](http://jsbin.com/yabuwa/edit?html,js,output) - DEPRECATED. USE MODERN COMPONENTS
- [Video chooser/player](http://jsfiddle.net/up2nv7Lm/) + example of paging a long list