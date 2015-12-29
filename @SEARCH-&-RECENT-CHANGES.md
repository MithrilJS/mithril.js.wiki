Last Update: 151229
## The entire wiki catted together for easy searching (not so good for reading)

### RECENT ADDITIONS
#### (or see [complete history](https://github.com/lhorie/mithril.js/wiki/_history))
Nghia (lim) Hoang limdauto@gmail.com <pre>Updated JOBS (markdown)</pre> Nghia (lim) Hoang limdauto@gmail.com <pre>Updated JOBS (markdown)</pre> Pierre-Yves Gérardy pygy79@gmail.com <pre>Added j2c and mithril-j2c</pre> Dominik Dumaine d_dumaine@yahoo.com <pre>Added Mithril-map-router from @jaforbes</pre> Leo Horie leohorie@hotmail.com <pre>Updated Who Uses Mithril (markdown)</pre>


### THE ENTIRE WIKI

Last Update: 151127
## The entire wiki catted together for easy searching (not so good for reading)

### RECENT ADDITIONS
#### (or see [complete history](https://github.com/lhorie/mithril.js/wiki/_history))
Isiah Meadows impinball@gmail.com <pre>Updated Components (markdown)</pre> Isiah Meadows impinball@gmail.com <pre>Another part of the mass cleanup.</pre> Isiah Meadows impinball@gmail.com <pre>Updated Helpers and Extensions (markdown)</pre> Isiah Meadows impinball@gmail.com <pre>Another part of the mass cleanup.</pre> Isiah Meadows impinball@gmail.com <pre>Updated Community Projects (markdown)</pre>


### THE ENTIRE WIKI

**Here you will find a list of projects created by Mithril users. Feel free to contribute.**<br>
*Smaller code snippets can be found in [Recipes and Snippets](./Recipes-and-Snippets)*

***

## Table of Contents

- [Starter Kits](./Developer-Tools#starter-kits)
- [Preprocessors - JS • MSX • CSS](./Developer-Tools#preprocessors)
- [CSS Styles](#styles) - for CSS animations see next section
- [Theming](#theming) - bootstrap, polymer, material design components/themes
- [Animation](#animation) - also see [Animation](./Recipes-and-Snippets#animation) section in Recipes and Snippets
- [Routing](#routing)
- [Custom events](#custom-events) - incl.Pub/Sub - also see [here](./Helpers-and-Extensions#events)
- [Testing](#testing)
- [Isomorphism](#isomorphism) (server-side javascript)
- [Database Connectivity](#databases)
- [Internationalization](#Internationalization)
- [Components](./Components)
- [Storage](#storage)
- [User Interface](#user-interface)
- [Miscellaneous](#miscellaneous)
  - [Dependency Injection](#dependency-injection)
  - [Bi-directional bindings](#bi-directional-bindings)
  - [Firebase integration](#firebase-integration)
  - [Composable Apps](https://github.com/kopa-app/mithril-app)
  - [Other](#other)
- [Example Applications](./Example-Applications)
- [Pro Tips](#pro-tips)
- [Forks](#forks)
- [Uncategorized](#uncategorized)
- [LAB](#lab-experiments) - experiments that may lead to future projects

## Styles

- [messed-up-style](https://github.com/winterland1989/mss) - write modular, composable CSS in a functional way with pure javascript.

## Theming

- [mithril-bootstrap](https://github.com/ng-vu/mithril-bootstrap) - a lot of work has been done porting bootstrap to Mithril but the project is still in development.
- [Polythene](http://polythene.js.org/) - Polymer inspired modular implementation of Material Design
- [mithril-mdl](https://github.com/PaulAvery/node-mithril-mdl) - Material Design Lite components
- [Mithril Material Design Icons](https://github.com/ArthurClemens/mithril-material-design-icons) - Material Design SVG icons as Mithril elements

## Routing

- [Mithril-Router](https://github.com/Nijikokun/mithril-router) - Django style router for Mithril.js
- [Mithril-ui-router](https://github.com/kawan16/mithril-ui-router) - a state-based routing system for Mithril in a similar way than ui-router for Angular.js
- [Moria](https://github.com/gitter-badger/moria) - a routing system for Mithril
- [Very simple router wrapper](https://gist.github.com/ArthurClemens/1b06a661c14bdb369f7c) to perform some action on route changes, for example call analytics
- [Mithril-map-router](https://www.npmjs.com/package/mithril-map-router) Map route changes like you map arrays

## Animation

- [mithril.animate](http://jsguy.github.io/mithril.animate/) A tiny library that allows you to declaratively bind CSS3 transition and transform animations to your Mithril elements via model properties. *UPDATE:* Now it's easier to add animations, and I've added keyframe animations: http://jsguy.github.io/mithril.animate/#Using_a_keyframe_binding
- [animator.js](https://gist.github.com/barneycarroll/c69fbe0786e37c941baf) A factory for decorating Mithril modules / views / elements with incoming and outgoing animations.
- [mithril-transition](https://github.com/geut/mithril-transition) A lightweight library for Mithril to create your own custom transitions based on the lifecycle of your components. ~~[DEMO](https://jsfiddle.net/tinchoz49/4vqwjehk/)~~ [Improved DEMO](http://jsfiddle.net/tinchoz49/ckounhoz/)

## Custom Events

- [Mithril-touch](https://gist.github.com/webcss/debc7b60451f2ad2af41) - handle touch and mouse events evenly with Mithril. Supports tap, dbltap, taphold (longpress), swipeleft, swiperight, swipeup, swipedown.
- [eventsMixin](https://gist.github.com/webcss/98fba43578c2954dd5cb#file-eventsmixin-js) - eventsMixin for Mithril for pain-free cross-component communication. Uses browser DOM events. Registered events are automatically removed on unload of component controller.
- [PubSub mixin](https://gist.github.com/webcss/98fba43578c2954dd5cb#file-eventsmixin-js) - uses custom events
- [PubSub](https://gist.github.com/jakobdamjensen/c63f179023556ef68ac4) - utilizes the browser eventsystem - communication between components
- [mithril.bindings with pub/sub](https://github.com/jsguy/mithril.bindings) Succinct `bi-directional bindings` with pub/sub and the ability to create custom bindings.

## Testing

- [mithril-query](https://github.com/StephanHoyer/mithril-query) A virtual Dom querying library to make traversal of templates easier for testing.

## Isomorphism

- [mithril-node-render](https://github.com/StephanHoyer/mithril-node-render) A node renderer that converts Mithril views to HTML on server side ([example usage](https://github.com/StephanHoyer/mithril-isomorphic-example))
- [misojs](https://github.com/jsguy/misojs) - Isomorphic JavaScript framework using Mithril (see [this post]((https://groups.google.com/forum/#!topic/mithriljs/pxpj2MMIRYs))
- [mithril-isomorphic](https://github.com/Satyam/mithril-isomorphic) - another attempt at making Mithril work both [on the client and the server](https://gist.github.com/StephanHoyer/bddccd9e159828867d2a).

## Databases

- [Mithril Postrest](https://github.com/catarse/mithril.postgrest) - Help you authenticating in a PostgREST server

## Internationalization

- [Mithril-translate](https://github.com/kawan16/mithril-translate) - i18n for your Mithril applications
- [translate.js](https://github.com/StephanHoyer/translate.js) - i18n translations with support for placeholders and multiple plural forms
- [Example in production](https://github.com/flarum/core/blob/master/js/lib/Translator.js)

## Storage

- [Mithril-storage](https://github.com/kawan16/mithril-storage) - A storage library for your Mithril applications (cookies, localStorage, sessionStorage, in-memory). 


## User Interface

- [Mithril Pagination](https://github.com/PebbleRoad/mithril.paginate) - A Pagination component
- [Mithril Slider](https://github.com/ArthurClemens/mithril-slider) - Content slider for Mithril
- [Mithril Page Slider](https://github.com/ArthurClemens/mithril-page-slider) - Page slider for Mithril
- [SVG icon example](https://www.snip2code.com/Snippet/196199/SVG-Icons-with-mithril-js) - Read about [SVG in the documentation](http://lhorie.github.io/mithril/mithril.html#svg)
- [MMSVG - Mithril-ified SVG icons](https://github.com/ArthurClemens/mmsvg) - to `require` SVG icons in JS code

## Miscellaneous

### Dependency Injection

- [mithril-di](https://github.com/ilsenem/mithril-di) - a small utility tool to enable `dependency injection` ([usage example](https://github.com/ilsenem/mithril-todo))

### Bi-directional Bindings

- [mithril.bindings](https://github.com/jsguy/mithril.bindings) - Succinct bi-directional bindings with pub/sub and the ability to create custom bindings.
- [bidi.js by Barney Carroll](https://gist.github.com/barneycarroll/5b027897c6f07f131609) - Component with bi-directional bindings. Can be used as extension to Mithril view language by patching m() [bidi example](http://jsfiddle.net/barney/g3zudyd3/) Uses the modulator extension.

### Firebase integration

- [m.firebase](https://gist.github.com/webcss/5d59d15fb07204c7d732#file-m-firebase-js) - use [Firebase](https://www.firebase.com) in conjunction with Mithril.

### Other

- [Mithril.Elements](https://github.com/philtoms/mithril.elements) - composable custom element types for Mithril
- [Modulator](https://gist.github.com/barneycarroll/0e3c1b9811b47c012b13) - an alternative to `m.component` with a focus on precise controller identity, without mandating unique DOM elements per component
- [Superflux](https://github.com/dvcolgan/superflux), an opinionated model layer for Mithril based on Flux
- [Mithril Solr](https://github.com/PebbleRoad/mithril-solr) - A Front-end Interface to Solr

## Pro Tips

- [Naming, wrapping m.request, wrapping a layout, coding style for controllers to avoid 'this'](https://codereview.stackexchange.com/questions/68447/basic-singlepage-blog-application/68465#68465?newreg=bbe617310ffb4c11b7ecb832a8d6d625) - Leo comments on Stack Exchange

## Forks

- [mReact](https://github.com/ybybzj/m-react), React like rendering library built on top of mithril's rendering engine

## Uncategorized

- Proposals for event delegation/capturing ([1](https://groups.google.com/d/msg/mithriljs/EHBD2cHDiY8/ZfsiLdXBYwUJ), [2](https://gist.github.com/barneycarroll/16cdf52722f6addbdcd9), [3](https://www.npmjs.com/package/delegated))
- [Finite State Machine (FSM)](https://gist.github.com/pelonpelon/aad56813a99946d64f38) using Mithril v0.1 routing.

## Lab experiments

- [MALT](https://github.com/Satyam/malt) - Flux Experiments with alt.js
- [mithril-objectify](https://github.com/tivac/mithril-objectify/) - Optimize m() calls into simple JS objects via API, CLI, or Browserify
- [arkenstone](https://github.com/barneycarroll/arkenstone) - Powerful and flexible componentization for Mithril**Links to Mithril component examples.**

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
- [Video chooser/player](http://jsfiddle.net/up2nv7Lm/) + example of paging a long list## Table of Contents

- [General Tools](#general-tools)
- [Starter Kits](#starter-kits)
- [Preprocessors - JS • MSX • CSS](#preprocessors)

## General Tools

- [LiveReload Gulp plugin](https://github.com/AlexeyGrishin/gulp-livereload-mithril) - [LiveReload](http://livereload.com) for JS files ([demo](https://github.com/AlexeyGrishin/live-reload-mithril-demo))
- [Mithril with Amok](https://gist.github.com/barneycarroll/de16bdff255344873439) - Amok offers live editing of running JS scripts [VIDEO DEMO](https://www.youtube.com/watch?v=J_03XPotBoQ)
- Sublime Text shortcuts - [sublime package](https://packagecontrol.io/packages/Mithrilizer) or add [json file](https://gist.github.com/Bondifrench/5fab0beeddb901ddcea1) to User packages

### Starter Kits

- [mithril-starter-kit](https://github.com/MakiBM/mithril-starter-kit) - Functional, test driven and modern js toolset for building webapps
- [mithril-rails](https://github.com/mrsweaters/mithril-rails) - a Rails gem that includes MSX
- [mithril-boilerplate](https://github.com/velveteer/mithril-boilerplate) - A setup to get up and running with Mithril in an NodeJS environment. Includes LESS.
- [Another Mithril boilerplate](https://github.com/ng-vu/mithril-boilerplate) - Another setup to get up and running with Mithril in NodeJS. Includes MSX, LESS and Bootstrap.
- [Mithril CoffeeScript starter](https://github.com/Whoaa512/mithril-coffee-gulp-seed) - Basic setup for Mithril with CoffeeScript, Browserify, LESS, and Bootstrap out of the box.
- [mithril-hx](https://github.com/ciscoheat/mithril-hx) - Mithril for the modern cross-platform language [Haxe](http://haxe.org).
- [mithril-quickstart](https://github.com/konsumer/mithril-quickstart) - Quick start with NodeJs, Express, themable using bootswatch, authentication using JWT+bcrypt+mongodb and in-memory dev mongodb
- [node-catapult](https://github.com/mindeavor/node-catapult) - A minimal starter project that includes express, browserify, and Mithril. Built for ease of extension for your own needs.
- [Basic todo, with babel and msx](https://github.com/kolodny/mithril-todo-msx)
- [generator-mithril-webpack](https://www.npmjs.com/package/generator-mithril-webpack) - Yeoman generator for Mithril applications using ES6 and Webpack
- [Mixed MVC framework](https://github.com/y0ke/MithrilBackboneMVC) using Mithril for the Controller and View and Backbone for the Events, Model, and Collection.
- [jspm-mithril](https://github.com/capaj/jspm-mithril) - Mithril.js boilerplate with hot reloading modules: standard, jsdom, husky, grunt, chai
- [Mithril-Redux Starter](https://github.com/bmartel/mithril-redux-starter-webpack) with Webpack
- [Mithril-Redux Starter](https://github.com/mijime/mithril-redux-starter-hmr) with Browserify and [browserfy-hmr](https://npmjs.com/package/browserify-hmr) (hot model replacement)

## Preprocessors

- [mithril-objectify](https://github.com/tivac/mithril-objectify) - API, CLI, or Browserify transform - optimize `m()` calls to JS objects - for speed
- [MSX](https://github.com/insin/msx) - React-based preprocessor that allows Mithril templates to be written with HTML syntax (e.g. `<div></div>` instead of `m("div")`)
- [msx-reader](https://github.com/sdemjanenko/msx-reader) - another MSX reader for JavaScript, powered by sweet.js
- [mithrilify](https://github.com/sectore/mithrilify) Browserify transform for converting Mithril view templates
- [mithril.sugarTags](https://github.com/jsguy/mithril.sugartags) Sugar'd tags for use with Mithril views, much nicer and succinct compared to normal view definitions with the same benefits
- [Mithril Material Design Icons](https://github.com/ArthurClemens/mithril-material-design-icons) - Material Design SVG icons as Mithril elements
- [jade-mithrilier](https://github.com/imrefazekas/jade-mithrilier) - A design-focused abstraction layer over Mithril. Provides a small utility library to allow you to better harmonise your MVC strategy with server-side models and rendering processes
- [mss - CSS library/compiler](https://github.com/winterland1989/mss/) - Compiles javascript objects into CSS then inserts it into the \<head\> of the document. [EXAMPLE](https://github.com/winterland1989/mss/#applications) with Mithril (uses coffeescript)**LINKS to independent applications using Mithril**

***Examples to study and emulate***<br>
*for something a little more basic, the* [starter kits](https://github.com/lhorie/mithril.js/wiki/Community-Projects#starter-kits) *tend to have an example application*

***

- [todomvc-mithril](https://github.com/jpmonette/todomvc-mithril) - an implementation of TodoMVC in Mithril

- [TodoMVC.com](https://github.com/tastejs/todomvc/tree/gh-pages/examples/mithril) - not always up-to-date with the current version of Mithril, but worth a look.

- [todoMVC in livescript](https://github.com/farzher/mithril-livescript-todomvc) Possibly the smallest todomvc implementation

- [todoMVC by nordfjord](https://github.com/nordfjord/mithrilexamples/tree/master/todomvc)

- [Infinite Scroll](https://github.com/ArthurClemens/mithril-infinite) - by ArthurClemens
- [Slider](https://github.com/ArthurClemens/mithril-slider) - by ArthurClemens
- [Page Slider](https://github.com/ArthurClemens/mithril-page-slider) - by ArthurClemens

- [chessground](https://github.com/ornicar/chessground) A featureful, multipurpose chess board UI with mobile support. To be used standalone, or as a Mithril component.

- [lichess.org](https://github.com/ornicar/lila/tree/master/ui) The second most popular chess server. Uses 7 distinct mithril projects to handle playing, puzzles, analysis, tournaments, and more.

- [Myth player](https://github.com/altunyurt/myth-player) A simple html5 video player

- [Node-Mithril-Chat](https://github.com/Bondifrench/Node-Mithril-Chat) - A sample chat app using NodeJS ExpressJS Socket.io and Mithril (Bondifrench)

- [SchoolHouseRock](http://collegequest.js.org/) demo game built with Mithril in a week-end game jam by [Josh Galvin](https://github.com/JoshGalvin), source code can be found [here](https://github.com/SchoolHouseRock/CollegeQuest)

- [Captain Vocab](http://ludumdare.com/compo/ludum-dare-32/?action=preview&uid=2293) MMO demo game, defeat monsters by learning Spanish vocabulary, that you can play [here](http://captainvocab.com/) and where you can see the source [here](https://github.com/denaje/captainvocab) 

- [Github Who to Follow](http://plnkr.co/edit/e5dv97?p=preview) - Example of using a public API

- [RSS Feed Reader](http://jsbin.com/didolo/2/edit?js,output) - Another Example of using a public API

- [Treebeard](http://caneruguz.github.io/treebeard/demo/index.html) - Hierarchical data renderer built with Mithril

- [ListKit on Github](https://github.com/ninive/listkit) - Public list manager - [DEMO](http://listkit.co/)

- [Mithril/Haxe webshop](http://ciscoheat.github.io/webshop) - An simple online shopping demo site, written in [Haxe](http://haxe.org) (a js transpiler) and Mithril. Source code linked.

- [Slide Presentation Tool](http://caneruguz.github.io/ahdience/) - impressive! (uses v0.1.21) - [github repository](https://github.com/caneruguz/ahdience)

- [Mithril-live-editing](https://github.com/JAForbes/mithril-live-edit) - A demonstration of a live editing using Mithril + Electron (formerly Atom)

- [mithril-slides](https://github.com/wulab/mithril-slides) - A simple presentation app written with Mithril - [Demo](http://codepen.io/wulab/full/azxxvW)

- [github-event-viewer](https://github.com/meganemura/github-event-viewer) - GitHub Event Viewer for repository events - [Demo](https://meganemura.github.io/github-event-viewer/)

- [Kakuzuge](https://github.com/hico-horiuchi/kakuzuke) - **Current Streak** table of Github users you follow

- [mithril-admin](https://github.com/kopa-app/mithril-admin) - Admin interface for RestFull web-services

- [funkollect.io](http://funkollect.io/) - Funko Pop! collection manager

- [Mithril version of React-employee-directory](https://github.com/Bondifrench/mithril-employee-directory) - Sample Mobile Application with Mithril and Cordova

- [mithril-trader](https://github.com/Bondifrench/mithril-trader) - Real Time Trader Desktop with Mithril, Node.js and Socket.io

- [kyill-thrill](https://github.com/eiriksm/kyll-thrill) - a small single-request blog tool that uses Jekyll and Mithril

- [WebSheet](https://github.com/hmnimk/WebSheet) - A collaborative, real-time spreadsheet application which uses Mithril, Node.js, and Socket.io.
**Common questions found on [Gitter](https://gitter.im/lhorie/mithril.js), [Google Groups](https://groups.google.com/forum/#!forum/mithriljs), and [Stack Exchange](http://stackoverflow.com/search?tab=newest&q=mithril)**<br>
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
  '/:other': my404component
});
```

### What's next for Mithril?

Check out [#802](https://github.com/lhorie/mithril.js/issues/802) for a curated list of what is being discussed/developed for future Mithril additions.**A collection of extensions to vanilla Mithril that you might find useful.**


- [View Helpers](#view-helpers)
- [Component Helpers](#component-helpers)
- [Network Extensions](#network-extensions)
- [Database Connectivity](Community-Projects#databases)
- [Router Helpers](#router-helpers)
- [Events](#events)
- [Helpers for m.prop](#utilities-for-mprop)

***

## View Helpers

- [mithril-n](https://github.com/tomekwi/mithril-n) - raw DOM nodes in Mithril templates
- [Stephan Hoyer's collection of view helpers](https://gist.github.com/StephanHoyer/85068ae7b0a174216d00)

```js
m.withValue = function (callback) {
  return m.withAttr('value', callback)
}
```

## Component Helpers

### m.initComponent

This helper allows you to create an instance of a component and manage it yourself. Useful for when you want explicit control over your component's lifecycle, e.g. you want to control when your controller gets initialized.

```js
m.initComponent = function (component, defaultOptions, defaultContent) {
  var ctrl = new component.controller(options)

  ctrl.render = function (options, content) {
    return component.view(
      controller,
      options || defaultOptions,
      content || defaultContent)
  }

  return ctrl
}
```

Example use:

```js
var UserList = {
  controller: function () { /* ... */ },
  view: function () { /* ... */ }
}

var App = {
  controller: function () {
    this.userList = m.initComponent(UserList, {users: [ /* ... */ ]})
  },

  view: function (ctrl) {
    return m('.app', [
      m('h1', "My App"),
      ctrl.userList.render()
    ])
  }
}
```

## Network Extensions

Helpers that deal with AJAX requests and the like.

### m.deferred.resolve

This simple helper allows you to mock a promise with a successful value. Useful for AJAX cache layers and mocking server responses.

```js
m.deferred.resolve = function (value) {
  var deferred = m.deferred()
  deferred.resolve(value)
  return deferred.promise
}
```

### m.deferred.reject

This simple helper allows you to mock a rejected promise. Useful for mocking server responses.

```js
m.deferred.reject = function (value) {
  var deferred = m.deferred()
  deferred.reject(value)
  return deferred.promise
}
```

## Router Helpers

### Route Wrapper

```js
function Route(module, name) {
  return {
    controller: function() {
      // Do something generic like calling Google Analytics from here
      console.log("Router", name)
      return new module.controller()
    },

    view: module.view
  }
}

m.route(document.getElementById("page"), "/", {
    "/": Route(app, "app"),
    "/project/:id": Route(project, "project")
})
```

## Events

### Pub/Sub mixin

See this [gist](https://gist.github.com/webcss/98fba43578c2954dd5cb).

Utilizes the browser's event system. Useful in cases where you need communication between independent components. Registered events are automatically removed with onunload while preserving any pre-existing onunload handler.

```js
function eventsMixin(target) {	
  var subscriptions = []
  target.broadcast = function(type, payload) {
    document.dispatchEvent(new CustomEvent(type, {
      detail: payload,
      bubbles: true,
      cancelable: true
    }))
  }

  target.subscribe = function (type, callback, capture) {
    capture = !!capture
    subscriptions.push([type, callback, capture])
    document.addEventListener(type, callback, capture)
  }

  target.ignore = function(type, callback, capture) {
    capture = !!capture
    for (var i = 0; i < subscriptions; i++) {
      var sub = subscriptions[i]
      if (sub[0] === type && sub[1] === callback && sub[2] === capture) {
        subscriptions.splice(i, 1)
      }
    }

    document.removeEventListener(type, callback, capture)
  }

  // save a reference to a possible present unload method
  var savedUnload = target.onunload || null

  target.onunload = function () {
    for (var i = 0; i < subscriptions; i++) {
      document.removeEventListener.apply(document, subscriptions[i])
    }
    subscriptions = []
    if (savedUnload) savedUnload.call(target)
  }

  return target
}
```

Example Use:

```js
var obervableObject = eventsMixin({})

var component1 = {
  controller: function () {
    observable.subscribe('myFancyEvent', function (e) { /* ... */ })
    observable.broadcast('myOtherEvent', 'data')
  }
}

var component2 = {
  controller: function () {
    observable.subscribe('myOtherEvent', function (e) { /* ... */ })
    observable.broadcast('myFancyEvent', 'data')
  }
}
```

## Utilities for m.prop

### m.prop with change callback

Do something when an m.prop changes

```js
m.prop = (function (old) {
  return function (store, callback) {
    var wrapped = m.prop(store)
    if (!callback) return wrapped
    return function (value) {
      if (arguments.length) callback(value)
      return wrapped.apply(null, arguments)
    }
  }
})(m.prop);

// Example use
var myDomDestroyer = m.prop("", function () {
  // Mwahahaha!
  var head = document.getElementsByTagName("body")[0]
  head.parentElement.removeChild(head)

  var body = document.getElementsByTagName("body")[0]
  body.parentElement.removeChild(body)
})
```

### Redraw on m.prop update

```js
m.prop = (function (old) {
  return function (store) {
    var wrapped = old(store)
    return function (value) {
      var res = wrapped.apply(null, arguments)
      if (arguments.length) m.redraw()
      return res
    }
  }
})(m.prop);
```

### Replace m.prop with a POJO

m.prop is sometimes difficult to debug. [See this gist for a replacement](https://gist.github.com/mindeavor/0bf02f1f21c72de9fb49).## Welcome to the Mithril wiki!

**Here you will find links to useful resources, tools, and a few of the many projects that use Mithril.**

*Did you build something with Mithril? Share it here!*

**[Main Site](http://mithril.js.org) | [Getting Started](http://mithril.js.org/getting-started.html) | [API](http://mithril.js.org/mithril.html) | [Mithril Blog](http://lhorie.github.io/mithril-blog) | [Community](http://lhorie.github.io/mithril/community.html)**

### Community

- [Community Projects](./Community-Projects)
- [Jobs](./JOBS)
- [Who Uses Mithril](./Who-Uses-Mithril)
- [Reviews, Experiences, Use Cases, Performance](./Reviews-&-Experiences)
- [Recent Wiki Additions](https://github.com/lhorie/mithril.js/wiki/_history)

### Learn

- [Tutorials](./Tutorials-&-Videos-&-Slides)
- [Starter Kits](./Community-Projects#starter-kits)
- [Recipes and Snippets](./Recipes-and-Snippets)
- [Example Applications](./Example-Applications)
- [FAQ](./FAQ)

### Tools

- [Developer Tools](./Developer-Tools)
- [Testing](./Community-Projects#testing)
- [Helpers, Extensions, and Mixins](./Helpers-and-Extensions)
- [Components](./Components)

### Finding Answers

- Check out the [FAQ](./FAQ).
- Browse the [Recipes and Snippets](./Recipes-and-Snippets).
- Search Google: e.g. [`dependency injection site:lhorie.github.io OR site:mithril.js.org`](https://www.google.com/search?q=dependency+injection+site:lhorie.github.io+OR+site:mithril.js.org).
- Search [Stack Overflow](http://stackoverflow.com/search?tab=relevance&q=mithril%20%5bmithril.js%5d%20or%20%5bjavascript%5d)
- Search the [GitHub Issues](https://github.com/lhorie/mithril.js/search?q=dependency+injection&type=Issues&utf8=%E2%9C%93)
- Search on [Search & Recent Changes Topics](./@SEARCH-&-RECENT-CHANGES).
- Ask in [Google Groups](https://groups.google.com/forum/#!forum/mithriljs).
- Ask in [Gitter](https://gitter.im/lhorie/mithril.js).**Job openings where Mithril is mentioned as a requirement or a recommendation**
<BR>*If you are aware that a particular posting has been filled, please delete it*

***

- [The Muse](https://www.themuse.com/jobs/themuse/vp-of-engineering) - VP of Engineering
- [Human Design](http://humandesign.agency/) - Senior Web Developer [Twitter @beinghumanis](https://twitter.com/iammattnull/status/610537914045313024)
- [Looking for a JS developer interested in building a modern, responsive CMS](https://groups.google.com/forum/#!topic/mithriljs/jww4dqBh6Vc)
- [Yummly](http://www.jsco.re/4j55) - Front End Engineer
- [agency listing](http://www.agence-e.fr/developpeur/developpeur/developpeur-front-end/developpeur-front-end-mithril-js) - Front End Developer (in French)**Have a problem?**

- Check out the [FAQ](./FAQ).
- Check out the [Getting Started](http://mithril.js.org/getting-started.html) page.
- Check the pertinent section of [the API](http://mithril.js.org/mithril.html).
- Check out [Leo's excellent blog posts on Mithril](http://lhorie.github.io/mithril-blog).

Then come back here if you're still stuck.

***

## Table of Contents

- [Popular posts](#popular-posts) from [Leo's blog](http://lhorie.github.io/mithril-blog/)
- [Community Contributions](#community-contributions)
  - [Authentication](#authentication)
  - [Infinite Scroll](./Components#infinite-scroll)
  - [Drag-and-Drop](#drag-and-drop)
  - [Routing](#routing)
  - [Loading indicators](#loading-indicators)
  - [Animation](#animation) - also see [Animation](./Community-Projects#animation) section of Community Projects
  - [Mashups](#mashups) - Mithril integration with other technologies
  - [Misc](#misc)


## Popular posts from [Leo's blog](http://lhorie.github.io/mithril-blog/)

- [Layout helper](http://lhorie.github.io/mithril-blog/better-templates-with-fp.html) - Using higher order functions to create sub-templates
- [Module partial application](http://lhorie.github.io/mithril-blog/module-partial-application.html) - Use of sub-modules, partial application
- [Cache helper](http://lhorie.github.io/mithril-blog/piggybacking-requests-in-a-widgety-world.html) - Use of cache object to avoid duplication of m.requests
- [View language](http://lhorie.github.io/mithril-blog/extending-the-view-language.html) - Use of wrapper function for attribute transformers, handling event handler conflicts by monkeypatching
- [Mapping view models](http://lhorie.github.io/mithril-blog/mapping-view-models.html) - Use of view model, viewModel map, lazy map, separation UI state (application data) and domain data, Barney's animator function
- [CSS componentization](http://lhorie.github.io/mithril-blog/when-css-lets-you-down.html) - Use of transformer functions and recursive pattern matching for handling of CSS
- [Form handling](http://lhorie.github.io/mithril-blog/asymmetrical-data-bindings.html) - Use of data-binding helper function, bi-directional bindng, use of the browser's event delegation system
- [Table sorting](http://lhorie.github.io/mithril-blog/vanilla-table-sorting.html) - Table sorting helper, taking advantage of event-propagation
- [Dependency injection](http://lhorie.github.io/mithril-blog/just-what-the-doctor-prescribed.html) - Re-usable controllers, passing an 'options' argument to the controller
- [Wrapping m.request](http://lhorie.github.io/mithril-blog/wait-for-it.html) - How to show Loading icon before m.request completes, use of cache object, use of 'background: true'
- [Class and Models within Mithril controllers](http://lhorie.github.io/mithril-blog/prototypes-closures-and-the-zen-of-javascript-oop.html) - Closure-based approach or this.based approach, class  inheritance, private properties, lexical scoping, see also comments from Barney Carroll on use of factories, prototypal inheritance
- [Use of Third party libraries, animations](http://lhorie.github.io/mithril-blog/velocity-animations-in-mithril.html) - Use of `config` to handle real DOM elements and arbitrary DOM manipulation, use of helper function with `element, isInitialized, context`, example of`fadesIn` and `fadesOut`, running an arbitrary callback when an animation finishes.
- Another [example](https://gist.github.com/lhorie/07c61012aaa2f196c9d4) of using a third party libary (jQuery) and the `config` attribute to create a simple modal

## Community Contributions

### Authentication

- [User Authentication with tokens](https://gitter.im/lhorie/mithril.js?at=553b5129dcf9be9c3da2b498)
- [User Authentication with tokens 2](https://gitter.im/lhorie/mithril.js?at=55a39b2fadc533306a5d73f8)
- [Minimal Authentication](http://jsfiddle.net/iamjohnlong/7qcd4tak)
- [Authentication with conditional routing](https://gist.github.com/iamjohnlong/bf30a0bd32608fb7131f)
- [Authentication with conditional routing (Generalized, IE11+)](https://gist.github.com/impinball/2e1a78f24f1979f2b7eb)

### Routing

- [Basic routing example](http://jsbin.com/gonuvo/edit?js,output) - switch routes from component
- [Wildcard routes](https://gitter.im/lhorie/mithril.js?at=553bdd1763c55be30636a16b)
- [Simple router wrapper](https://gist.github.com/ArthurClemens/1b06a661c14bdb369f7c)
- [Unique routes for page with/without overlay](http://jsbin.com/zutisu/4/edit?html,js,output)
- [Persist controller between route changes](http://jsbin.com/jehumo/4/edit)
- [Sort Routes Logically](https://gist.github.com/maranomynet/b3070a9aa08219566508) 
- [Common header and footer on route change 1](http://jsfiddle.net/barney/7j4xgeye/)
- [Common header and footer on route change 2](http://jsfiddle.net/7j4xgeye/72/)
- [Route dispatcher](http://jsbin.com/zenolu/edit?js,output) - deal with variable and unknown/unfound 404 routes

### Model Patterns

- [A store-based model layer](https://gist.github.com/mindeavor/f7f88c1fe093159328a0)

### Drag-and-Drop

- [Integration with Dragula](http://codepen.io/henn1nk/pen/RWWrGo?editors=001)
- [Integration with Dragabilly](http://jsfiddle.net/barney/fog513ec/7/)

### Loading Indicators

- [Background AJAX Loading Indicator](https://gist.github.com/pelonpelon/06cfcb1d803e67f3f8cb)
- [Loading... spinner](http://jsbin.com/zuwime/1/edit?js,output)
- [Redraw after all m.requests are complete](http://jsbin.com/paluha/edit?js,output)

### SVG Charts and Mithril

- [Bar chart Example](http://jsfiddle.net/ramnathv/kmkL2gvr/6/) with D3.js
- [Scatter chart Example](http://jsfiddle.net/ramnathv/fzLazo6y/6/) with D3.js
- [Pie, Bar, Line & Scatter chart examples](http://codepen.io/bondifrench/pen/EVMQNL) with Paths-js

### Animation

- [Basic CSS animation](http://jsbin.com/radaze/4/edit?js,output)

### Mashups

- [Mithril + Meteor DDP](http://jsbin.com/kohifu/8/edit?html,js,output) Meteor's live data updating protocol

### Miscellaneous

- [Minimal inline MYSIWYG editor](http://codepen.io/henn1nk/pen/GpgZxK)
- [Angular-like data filtering on user input](http://jsfiddle.net/mindeavor/rpxwedje/)
- [Single component redraw](https://github.com/lhorie/mithril.js/pull/743)
- [Cursor Position](http://jsbin.com/mevuvi/1/edit?js,output) - uses config
- [Dropdowns (select boxes)](https://gist.github.com/pelonpelon/2fd055ec190cb49e37f4)
- [Flux for Mithril](https://gist.github.com/MattMcFarland/25fb4f0241530d2f421a) - mini howto guide
- [Tabs, jQuery integration](http://jsfiddle.net/f29gn25u/) with some animation
- [Mithril instance in an iFrame](https://github.com/lhorie/mithril.js/issues/698#issuecomment-116659355) - uses m.deps
- [Mithril ES6 Components](https://gist.github.com/tobscure/da3ddbadbc8c20891bb3) - gist using ES6 classes
- [Access controller instance from outer scope](http://jsbin.com/besicu/6/edit?html,js,output)
- [Sync 2 or more inputs](http://jsbin.com/dunagewudu/edit?html,js,output) - data binding
- [Date stored in model](http://jsbin.com/rujuxo/1/edit?js,output)
- [POST with a CORS XHR](https://gist.github.com/barneycarroll/6836bdb13f00048f920b) - Avoid preflight OPTIONS conflicts
- [onkeypress](https://gist.github.com/barneycarroll/31c1e305a37999a3473f) - onKey( 'enter', save ), etc
- [Execute multiple functions where one is expected](https://gist.github.com/barneycarroll/6671463fbe593b2bd8a8) - Useful for event handling. See comments for use case.
- [Component inheritance](https://gist.github.com/pelonpelon/bd07b3b76ce70b580639)
- [Different views](http://jsfiddle.net/537r54b5/7/) - Main showing 3 different views avoiding re-initialization of object and data
- [Unicode, whitespace, and HTML entities in Mithril views](https://gist.github.com/pelonpelon/e4740d2337d4f81cd0f0) - beyond the basic use of `m.trust()`
- [Multi-Tenancy example](https://gist.github.com/pelonpelon/46e7f61fc6ad78844710)
- [Multi-tenancy with component support](https://gist.github.com/dhinesh03/4408820e78d14738f979) - running multiple independently rendered modules
- [Pagination](http://jsbin.com/reveno/2/edit?js,output) - while maintaining data through route changes
- [Click list item to remove](http://jsfiddle.net/ciscoheat/dkyc0ryc/) - Uses GreenSock (GSAP) animation to fade
- [Form validation example](http://codepen.io/dontwork/pen/dYdOgo) - with Parsley, use of Regex in validation**Reviews and Experiences using the Mithril framework found on the internets**

***

- [Using RxJS with Mithril - Eric Ponto](http://www.ericponto.com/blog/2015/05/31/rxjs-and-mithril/)

- [Flarum front end](http://tobyzerner.com/mithril/) - Switch from Ember to Mithril - "Mithril is a breath of fresh air"

- [Interview about using Mithril.js](https://medium.com/@bjmfactory/mithril-js-interview-with-gilbert-425f4a28c415) - A long-time web developer describes how Mithril fits into his seven year history of front end JavaScript.

- [Mithril vs. Angular and React](https://medium.com/@l1ambda/mithril-vs-angular-vs-react-d0d659c24bae) - A user experience

##Performance
***Take these with a grain of salt***

- [Large Dataset](https://insin.github.io/ui-lib-samples/large-datasets/) - Mithril vs Angular vs React vs Riot

### Please refer to [Recipes and Snippets](Recipes-and-Snippets)

**This page will be disappearing soon.**

## Articles

- [Leo Horie's Blog Entries](http://lhorie.github.io/mithril-blog/) - A compendium of wisdom from a consummate professional

- Mithril.js: A Tutorial Introduction
  - [Part 1 (basics)](http://gilbert.ghost.io/mithril-js-tutorial-1/)
  - [Part 2 (nested components)](http://gilbert.ghost.io/mithril-js-tutorial-2/)

- [Dave's guide to Mithril.js](http://ratfactor.com/daves-guide-to-mithril-js?/shire)

- [Quick start guide for any node-based SPA with Mithril](http://jonatan.nilsson.is/quick-start-guide-for-any-node-based-spa-with-mithril/)

- [Mithril as a Game Engine](https://github.com/JoshGalvin/techdocs/blob/master/mithril-for-gaming.md)

- [Introductory Slideshow](http://www.slideshare.net/ShoyoKyo/js-framework-mithril) - in Japanese, but Mithril code clear

- [(Youtube) Let's Code - Building a chat app](https://www.youtube.com/watch?v=8Pzqxla9u1s) - Mithril integration  in lessons 5 and 6 (backend, socket.io, ui)


- [(Youtube) Mithril Intro at rvk.js meetup](https://www.youtube.com/watch?v=J-zTZtFdjFw) - includes online examples and slides

- [Talk with Slides to fork](https://github.com/StephanHoyer/mithril-talk) to introduce mithril to you local meetup

- [Intro - Slides](http://slides.com/einarnordfjord/deck#/) - (@nordfjord)

- [Flux for Mithril](https://gist.github.com/MattMcFarland/25fb4f0241530d2f421a) - mini-howto guide

- [Slides](http://slides.com/bondifrench/mithril-js) from my presentation at [@campjs](http://campjs.com/)
[Guild Wars 2](https://guildwars2.com) - Guild Wars 2 is using Mithril to power its in-game marketplace

[Lichess.org](http://Lichess.org) - The second largest chess website in the world (and mobile app). There's open source code available in its [main site repo](https://github.com/ornicar/lila), its [board engine repo](https://github.com/ornicar/chessground) (Chessground), and [mobile app repo](https://github.com/veloce/lichobile) (Lichobile).

[Techwalla](https://techwalla.com) - Tech reviews you can trust: Techwalla cuts through the noise with a single metascore and purchase recommendation based on reviews from around the web. The entire front end is Mithril powered and we are using mithril-node-render on the backend for server side rendering.

[90min.com](http://90min.com) - "After 3 intensive months, we deployed to production today our new front-end layer which is built upon Mithril and flux. For now, we are using it only for our post pages, though we plan to use it for other pages as well. Currently we have 27M unique users a month, so it may be one of the largest sites using Mithril" - Ron Schwartz

[IconFinder](http://iconfinder.com) - IconFinder uses Mithril for its more complex user interfaces, such as sales analytics.

[Memrise](https://memrise.com) - Memrise is an online learning platform for languages. We have been using mithril on various parts of our web application as well as internal content creation tools.

[Mashape](http://mashape.com) - Mashape is rebuilding the frontend of apianalytics.com w/ Mithril

[Flarum.org](http://flarum.org) - Flarum - a new generation forum software - used to Mithril to [replace its Ember-based frontend](http://tobyzerner.com/mithril/) and got noticeable performance and maintainability improvements

[Curate Science](http://www.curatescience.org.s3-website-us-east-1.amazonaws.com/#/login)

[Fusion TV](http://fusion.net/show/the-chris-gethard-show/) - The Chris Gethard Show website is a Mithril web app embedded into a Wordpress site

[Apcera](http://www.apcera.com) - Apcera uses Mithril to power the web-based UI for their Hybrid Cloud OS.

[RacingExtinction.com](http://RacingExtinction.com) - Racing Extinction is a documentary about the extinction of species by Oscar-winning director Louie Psihoyos, who directed the documentary The Cove. Racing Extinction premiered at the 2015 Sundance Film Festival and was picked up by Discovery Channel shortly after.

[Melpa.org](http://melpa.org/#/) - Milkypostman's Emacs Lisp Package Archive is an early adopter that ported its codebase from Angular to Mithril

[Klick.com](https://genome.klick.com) - Klick is the largest digital pharma marketing agency in North America. It uses Mithril in its intranet system, [Genome](https://www.klick.com/health/announcements/klick-health-intranet-named-one-of-worlds-top-10-for-2015/)

[RuneAudio.com](http://www.runeaudio.com/) - music player software for embedded hardware devices

[KopaApp](https://github.com/kopa-app/kopa) - A lightweight Kanban tool for Github and Gitlab collaboration

[Mailchimp Sync plugin for Wordpress](https://wordpress.org/plugins/mailchimp-sync/)

[Jarvis v2](https://github.com/martinp/jarvis2) - A dashboard framework designed to run on the Raspberry Pi. Featuring live-updating widgets using server-sent events. Can be easily extended to fit one's specific needs.
Server-side framework written in Python and all the widgets are written with Mithril.

[ListKit](http://listkit.co/) - Public list share - [Github](https://github.com/ninive/listkit)

[EquityEats](https://www.equityeats.com) - equity crowdfunding platform for restaurants and bars.

[ArenaNet](https://register.arena.net/) - online registration (buried in scripts.e9b4ae10.js)

[DSTLLRY&Co.](http://www.dstllry.co/) - Blog from Matt Keas, (using older Mithril v0.1.30) integrating pace.js(progress bar), showdown.js (for markdown) and Disqus (for blog comments) - [github repository](https://github.com/matthiasak/dstllry.co)

[Geut Studio](http://geutstudio.com) - Each layer of the logo is created with Mithril Components and animated with VelocityJS.

[Spanish Level Test for Android](https://play.google.com/store/apps/details?id=com.listenandlearn.spanishleveltest) - An educational spanish level test created with Mithril v2.1(next)

[Mail Developer](https://maildeveloper.com/demo) - HTML email editor.

[Abyss](https://abyss.online) - EPHEMERAL GROUP MESSAGING AND FILE SHARING

[Skunktime](http://skunktime.com/) - App to find what's open late at night in Thunder bay, Ontario

[NarraFirma](https://narrafirma.com/) - NarraFirma is a FOSS multi-user webapp with about forty virtual pages that is a companion to a Creative-Commons-licensed 700 page textbook called "Working with Stories in Your Community or Organization" (by one of the webapp authors). The webapp leads people step-by-step through a complex process called "Participatory Narrative Inquiry" that supports collective sensemaking about issues of importance to the community. The webapp was year-long labor of love by a wife/husband team (Cynthia Kurtz who did most of the application design based on her book / Paul Fernhout who did most of the coding and architecture). The webapp was first developed about three-quarters of the way towards completion in JavaScript and Dojo/Dijit/dgrid/GFX and then refactored into TypeScript and Mithril and D3 to make further development and maintenance easier (the git repository has over 3000 commits). The app can be hosted either as a WordPress plugin or as a Node.js app, where both backends support a custom triplestore architecture that the webapp clients communicate with via messages that cause Mithril updates in the clients. NarraFirma can be installed in a WordPress site with just a couple clicks via WordPress.org. The WordPress admin GUI also uses Mithril. Several pages of the webapp display interactive statistical graphs and interactive clustering diagrams using D3 code which is wrapped in Mithril. The webapp has a general purpose "grid with item panel" in Mithril as well as several other custom widgets (under webapp/source/applicationWidgets) which are composed into virtual pages defined by specification files using a panel builder approach. Source code is available under the GPLv2 or later on GitHub [here](https://github.com/pdfernhout/narrafirma). The main site also hosts an example project to play with.## This page will self destruct upon the next release.
In the meantime you can find Community Projects [here](../Community-Projects)
<br>
and Recipes and Snippets [here](../Recipes-and-Snippets)
#### But the [Wiki Home Page](../) is where you probably want to start**Here you will find a list of projects created by Mithril users. Feel free to contribute.**<br>
*Smaller code snippets can be found in [Recipes and Snippets](./Recipes-and-Snippets)*

***

## Table of Contents

- [Starter Kits](./Developer-Tools#starter-kits)
- [Preprocessors - JS • MSX • CSS](./Developer-Tools#preprocessors)
- [CSS Styles](#styles) - for CSS animations see next section
- [Theming](#theming) - bootstrap, polymer, material design components/themes
- [Animation](#animation) - also see [Animation](./Recipes-and-Snippets#animation) section in Recipes and Snippets
- [Routing](#routing)
- [Custom events](#custom-events) - incl.Pub/Sub - also see [here](./Helpers-and-Extensions#events)
- [Testing](#testing)
- [Isomorphism](#isomorphism) (server-side javascript)
- [Database Connectivity](#databases)
- [Internationalization](#internationalization)
- [Components](./Components)
- [Storage](#storage)
- [User Interface](#user-interface)
- [Miscellaneous](#miscellaneous)
  - [Dependency Injection](#dependency-injection)
  - [Bi-directional bindings](#bi-directional-bindings)
  - [Firebase integration](#firebase-integration)
  - [Composable Apps](https://github.com/kopa-app/mithril-app)
  - [Other](#other)
- [Example Applications](./Example-Applications)
- [Pro Tips](#pro-tips)
- [Forks](#forks)
- [Uncategorized](#uncategorized)
- [LAB](#lab-experiments) - experiments that may lead to future projects

## Styles

- [messed-up-style](https://github.com/winterland1989/mss) - write modular, composable CSS in a functional way with pure javascript.

## Theming

- [mithril-bootstrap](https://github.com/ng-vu/mithril-bootstrap) - a lot of work has been done porting bootstrap to Mithril but the project is still in development.
- [Polythene](http://polythene.js.org/) - Polymer inspired modular implementation of Material Design
- [mithril-mdl](https://github.com/PaulAvery/node-mithril-mdl) - Material Design Lite components
- [Mithril Material Design Icons](https://github.com/ArthurClemens/mithril-material-design-icons) - Material Design SVG icons as Mithril elements

## Routing

- [Mithril-Router](https://github.com/Nijikokun/mithril-router) - Django style router for Mithril.js
- [Mithril-ui-router](https://github.com/kawan16/mithril-ui-router) - a state-based routing system for Mithril in a similar way than ui-router for Angular.js
- [Moria](https://github.com/gitter-badger/moria) - a routing system for Mithril
- [Very simple router wrapper](https://gist.github.com/ArthurClemens/1b06a661c14bdb369f7c) to perform some action on route changes, for example call analytics

## Animation

- [mithril.animate](http://jsguy.github.io/mithril.animate/) A tiny library that allows you to declaratively bind CSS3 transition and transform animations to your Mithril elements via model properties. *UPDATE:* Now it's easier to add animations, and I've added keyframe animations: http://jsguy.github.io/mithril.animate/#Using_a_keyframe_binding
- [animator.js](https://gist.github.com/barneycarroll/c69fbe0786e37c941baf) A factory for decorating Mithril modules / views / elements with incoming and outgoing animations.
- [mithril-transition](https://github.com/geut/mithril-transition) A lightweight library for Mithril to create your own custom transitions based on the lifecycle of your components. ~~[DEMO](https://jsfiddle.net/tinchoz49/4vqwjehk/)~~ [Improved DEMO](http://jsfiddle.net/tinchoz49/ckounhoz/)

## Custom Events

- [Mithril-touch](https://gist.github.com/webcss/debc7b60451f2ad2af41) - handle touch and mouse events evenly with Mithril. Supports tap, dbltap, taphold (longpress), swipeleft, swiperight, swipeup, swipedown.
- [eventsMixin](https://gist.github.com/webcss/98fba43578c2954dd5cb#file-eventsmixin-js) - eventsMixin for Mithril for pain-free cross-component communication. Uses browser DOM events. Registered events are automatically removed on unload of component controller.
- [PubSub mixin](https://gist.github.com/webcss/98fba43578c2954dd5cb#file-eventsmixin-js) - uses custom events
- [PubSub](https://gist.github.com/jakobdamjensen/c63f179023556ef68ac4) - utilizes the browser eventsystem - communication between components
- [mithril.bindings with pub/sub](https://github.com/jsguy/mithril.bindings) Succinct `bi-directional bindings` with pub/sub and the ability to create custom bindings.

## Testing

- [mithril-query](https://github.com/StephanHoyer/mithril-query) A virtual Dom querying library to make traversal of templates easier for testing.

## Isomorphism

- [mithril-node-render](https://github.com/StephanHoyer/mithril-node-render) A node renderer that converts Mithril views to HTML on server side ([example usage](https://github.com/StephanHoyer/mithril-isomorphic-example))
- [misojs](https://github.com/jsguy/misojs) - Isomorphic JavaScript framework using Mithril (see [this post]((https://groups.google.com/forum/#!topic/mithriljs/pxpj2MMIRYs))
- [mithril-isomorphic](https://github.com/Satyam/mithril-isomorphic) - another attempt at making Mithril work both [on the client and the server](https://gist.github.com/StephanHoyer/bddccd9e159828867d2a).

## Databases

- [Mithril Postrest](https://github.com/catarse/mithril.postgrest) - Help you authenticating in a PostgREST server

## Internationalization

- [Mithril-translate](https://github.com/kawan16/mithril-translate) - i18n for your Mithril applications
- [translate.js](https://github.com/StephanHoyer/translate.js) - i18n translations with support for placeholders and multiple plural forms
- [Example in production](https://github.com/flarum/core/blob/master/js/lib/Translator.js)

## Storage

- [Mithril-storage](https://github.com/kawan16/mithril-storage) - A storage library for your Mithril applications (cookies, localStorage, sessionStorage, in-memory). 


## User Interface

- [Mithril Pagination](https://github.com/PebbleRoad/mithril.paginate) - A Pagination component
- [Mithril Slider](https://github.com/ArthurClemens/mithril-slider) - Content slider for Mithril
- [Mithril Page Slider](https://github.com/ArthurClemens/mithril-page-slider) - Page slider for Mithril
- [SVG icon example](https://www.snip2code.com/Snippet/196199/SVG-Icons-with-mithril-js) - Read about [SVG in the documentation](http://lhorie.github.io/mithril/mithril.html#svg)
- [MMSVG - Mithril-ified SVG icons](https://github.com/ArthurClemens/mmsvg) - to `require` SVG icons in JS code

## Miscellaneous

### Dependency Injection

- [mithril-di](https://github.com/ilsenem/mithril-di) - a small utility tool to enable `dependency injection` ([usage example](https://github.com/ilsenem/mithril-todo))

### Bi-directional Bindings

- [mithril.bindings](https://github.com/jsguy/mithril.bindings) - Succinct bi-directional bindings with pub/sub and the ability to create custom bindings.
- [bidi.js by Barney Carroll](https://gist.github.com/barneycarroll/5b027897c6f07f131609) - Component with bi-directional bindings. Can be used as extension to Mithril view language by patching m() [bidi example](http://jsfiddle.net/barney/g3zudyd3/) Uses the modulator extension.

### Firebase integration

- [m.firebase](https://gist.github.com/webcss/5d59d15fb07204c7d732#file-m-firebase-js) - use [Firebase](https://www.firebase.com) in conjunction with Mithril.

### Other

- [Mithril.Elements](https://github.com/philtoms/mithril.elements) - composable custom element types for Mithril
- [Modulator](https://gist.github.com/barneycarroll/0e3c1b9811b47c012b13) - an alternative to `m.component` with a focus on precise controller identity, without mandating unique DOM elements per component
- [Superflux](https://github.com/dvcolgan/superflux), an opinionated model layer for Mithril based on Flux
- [Mithril Solr](https://github.com/PebbleRoad/mithril-solr) - A Front-end Interface to Solr

## Pro Tips

- [Naming, wrapping m.request, wrapping a layout, coding style for controllers to avoid 'this'](https://codereview.stackexchange.com/questions/68447/basic-singlepage-blog-application/68465#68465?newreg=bbe617310ffb4c11b7ecb832a8d6d625) - Leo comments on Stack Exchange

## Forks

- [mReact](https://github.com/ybybzj/m-react), React like rendering library built on top of mithril's rendering engine

## Uncategorized

- Proposals for event delegation/capturing ([1](https://groups.google.com/d/msg/mithriljs/EHBD2cHDiY8/ZfsiLdXBYwUJ), [2](https://gist.github.com/barneycarroll/16cdf52722f6addbdcd9), [3](https://www.npmjs.com/package/delegated))
- [Finite State Machine (FSM)](https://gist.github.com/pelonpelon/aad56813a99946d64f38) using Mithril v0.1 routing.

## Lab experiments

- [MALT](https://github.com/Satyam/malt) - Flux Experiments with alt.js
- [mithril-objectify](https://github.com/tivac/mithril-objectify/) - Optimize m() calls into simple JS objects via API, CLI, or Browserify
- [arkenstone](https://github.com/barneycarroll/arkenstone) - Powerful and flexible componentization for Mithril**Links to Mithril component examples.**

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
- [Video chooser/player](http://jsfiddle.net/up2nv7Lm/) + example of paging a long list## Table of Contents

- [General Tools](#general-tools)
- [Starter Kits](#starter-kits)
- [Preprocessors - JS • MSX • CSS](#preprocessors)

## General Tools

- [LiveReload Gulp plugin](https://github.com/AlexeyGrishin/gulp-livereload-mithril) - [LiveReload](http://livereload.com) for JS files ([demo](https://github.com/AlexeyGrishin/live-reload-mithril-demo))
- [Mithril with Amok](https://gist.github.com/barneycarroll/de16bdff255344873439) - Amok offers live editing of running JS scripts [VIDEO DEMO](https://www.youtube.com/watch?v=J_03XPotBoQ)
- Sublime Text shortcuts - [sublime package](https://packagecontrol.io/packages/Mithrilizer) or add [json file](https://gist.github.com/Bondifrench/5fab0beeddb901ddcea1) to User packages

### Starter Kits

- [mithril-starter-kit](https://github.com/MakiBM/mithril-starter-kit) - Functional, test driven and modern js toolset for building webapps
- [mithril-rails](https://github.com/mrsweaters/mithril-rails) - a Rails gem that includes MSX
- [mithril-boilerplate](https://github.com/velveteer/mithril-boilerplate) - A setup to get up and running with Mithril in an NodeJS environment. Includes LESS.
- [Another Mithril boilerplate](https://github.com/ng-vu/mithril-boilerplate) - Another setup to get up and running with Mithril in NodeJS. Includes MSX, LESS and Bootstrap.
- [Mithril CoffeeScript starter](https://github.com/Whoaa512/mithril-coffee-gulp-seed) - Basic setup for Mithril with CoffeeScript, Browserify, LESS, and Bootstrap out of the box.
- [mithril-hx](https://github.com/ciscoheat/mithril-hx) - Mithril for the modern cross-platform language [Haxe](http://haxe.org).
- [mithril-quickstart](https://github.com/konsumer/mithril-quickstart) - Quick start with NodeJs, Express, themable using bootswatch, authentication using JWT+bcrypt+mongodb and in-memory dev mongodb
- [node-catapult](https://github.com/mindeavor/node-catapult) - A minimal starter project that includes express, browserify, and Mithril. Built for ease of extension for your own needs.
- [Basic todo, with babel and msx](https://github.com/kolodny/mithril-todo-msx)
- [generator-mithril-webpack](https://www.npmjs.com/package/generator-mithril-webpack) - Yeoman generator for Mithril applications using ES6 and Webpack
- [Mixed MVC framework](https://github.com/y0ke/MithrilBackboneMVC) using Mithril for the Controller and View and Backbone for the Events, Model, and Collection.
- [jspm-mithril](https://github.com/capaj/jspm-mithril) - Mithril.js boilerplate with hot reloading modules: standard, jsdom, husky, grunt, chai
- [Mithril-Redux Starter](https://github.com/bmartel/mithril-redux-starter-webpack) with Webpack
- [Mithril-Redux Starter](https://github.com/mijime/mithril-redux-starter-hmr) with Browserify and [browserfy-hmr](https://npmjs.com/package/browserify-hmr) (hot model replacement)

## Preprocessors

- [mithril-objectify](https://github.com/tivac/mithril-objectify) - API, CLI, or Browserify transform - optimize `m()` calls to JS objects - for speed
- [MSX](https://github.com/insin/msx) - React-based preprocessor that allows Mithril templates to be written with HTML syntax (e.g. `<div></div>` instead of `m("div")`)
- [msx-reader](https://github.com/sdemjanenko/msx-reader) - another MSX reader for JavaScript, powered by sweet.js
- [mithrilify](https://github.com/sectore/mithrilify) Browserify transform for converting Mithril view templates
- [mithril.sugarTags](https://github.com/jsguy/mithril.sugartags) Sugar'd tags for use with Mithril views, much nicer and succinct compared to normal view definitions with the same benefits
- [Mithril icon builder](https://github.com/ArthurClemens/mithril-icon-builder) - Converts SVG icons to Mithril elements, for instance [mmsvg](https://github.com/ArthurClemens/mmsvg)
- [jade-mithrilier](https://github.com/imrefazekas/jade-mithrilier) - A design-focused abstraction layer over Mithril. Provides a small utility library to allow you to better harmonise your MVC strategy with server-side models and rendering processes
- [j2c](http://j2c.py.gy) small CSS in JS library that comes with a [mithril adapter](https://github.com/j2css/mithril-j2c).
- [mss - CSS library/compiler](https://github.com/winterland1989/mss/) - Compiles javascript objects into CSS then inserts it into the \<head\> of the document. [EXAMPLE](https://github.com/winterland1989/mss/#applications) with Mithril (uses coffeescript)**LINKS to independent applications using Mithril**

***Examples to study and emulate***<br>
*for something a little more basic, the* [starter kits](https://github.com/lhorie/mithril.js/wiki/Community-Projects#starter-kits) *tend to have an example application*

***

- [todomvc-mithril](https://github.com/jpmonette/todomvc-mithril) - an implementation of TodoMVC in Mithril

- [TodoMVC.com](https://github.com/tastejs/todomvc/tree/gh-pages/examples/mithril) - not always up-to-date with the current version of Mithril, but worth a look.

- [todoMVC in livescript](https://github.com/farzher/mithril-livescript-todomvc) Possibly the smallest todomvc implementation

- [todoMVC by nordfjord](https://github.com/nordfjord/mithrilexamples/tree/master/todomvc)

- [ThreadItJS](http://mithril.threaditjs.com/) - TodoMVC spin-off that implements a Reddit/HN clone. Features AJAX, parameterized routes and recursive views in a <200 LOC app

- [Infinite Scroll](https://github.com/ArthurClemens/mithril-infinite) - by ArthurClemens
- [Slider](https://github.com/ArthurClemens/mithril-slider) - by ArthurClemens
- [Page Slider](https://github.com/ArthurClemens/mithril-page-slider) - by ArthurClemens

- [chessground](https://github.com/ornicar/chessground) A featureful, multipurpose chess board UI with mobile support. To be used standalone, or as a Mithril component.

- [lichess.org](https://github.com/ornicar/lila/tree/master/ui) The second most popular chess server. Uses 7 distinct mithril projects to handle playing, puzzles, analysis, tournaments, and more.

- [Myth player](https://github.com/altunyurt/myth-player) A simple html5 video player

- [Node-Mithril-Chat](https://github.com/Bondifrench/Node-Mithril-Chat) - A sample chat app using NodeJS ExpressJS Socket.io and Mithril (Bondifrench)

- [SchoolHouseRock](http://collegequest.js.org/) demo game built with Mithril in a week-end game jam by [Josh Galvin](https://github.com/JoshGalvin), source code can be found [here](https://github.com/SchoolHouseRock/CollegeQuest)

- [Captain Vocab](http://ludumdare.com/compo/ludum-dare-32/?action=preview&uid=2293) MMO demo game, defeat monsters by learning Spanish vocabulary, that you can play [here](http://captainvocab.com/) and where you can see the source [here](https://github.com/denaje/captainvocab) 

- [Github Who to Follow](http://plnkr.co/edit/e5dv97?p=preview) - Example of using a public API

- [RSS Feed Reader](http://jsbin.com/didolo/2/edit?js,output) - Another Example of using a public API

- [Treebeard](http://caneruguz.github.io/treebeard/demo/index.html) - Hierarchical data renderer built with Mithril

- [ListKit on Github](https://github.com/ninive/listkit) - Public list manager - [DEMO](http://listkit.co/)

- [Mithril/Haxe webshop](http://ciscoheat.github.io/webshop) - An simple online shopping demo site, written in [Haxe](http://haxe.org) (a js transpiler) and Mithril. Source code linked.

- [Slide Presentation Tool](http://caneruguz.github.io/ahdience/) - impressive! (uses v0.1.21) - [github repository](https://github.com/caneruguz/ahdience)

- [Mithril-live-editing](https://github.com/JAForbes/mithril-live-edit) - A demonstration of a live editing using Mithril + Electron (formerly Atom)

- [mithril-slides](https://github.com/wulab/mithril-slides) - A simple presentation app written with Mithril - [Demo](http://codepen.io/wulab/full/azxxvW)

- [github-event-viewer](https://github.com/meganemura/github-event-viewer) - GitHub Event Viewer for repository events - [Demo](https://meganemura.github.io/github-event-viewer/)

- [Kakuzuge](https://github.com/hico-horiuchi/kakuzuke) - **Current Streak** table of Github users you follow

- [mithril-admin](https://github.com/kopa-app/mithril-admin) - Admin interface for RestFull web-services

- [funkollect.io](http://funkollect.io/) - Funko Pop! collection manager

- [Mithril version of React-employee-directory](https://github.com/Bondifrench/mithril-employee-directory) - Sample Mobile Application with Mithril and Cordova

- [mithril-trader](https://github.com/Bondifrench/mithril-trader) - Real Time Trader Desktop with Mithril, Node.js and Socket.io

- [kyill-thrill](https://github.com/eiriksm/kyll-thrill) - a small single-request blog tool that uses Jekyll and Mithril

- [WebSheet](https://github.com/hmnimk/WebSheet) - A collaborative, real-time spreadsheet application which uses Mithril, Node.js, and Socket.io.
**Common questions found on [Gitter](https://gitter.im/lhorie/mithril.js), [Google Groups](https://groups.google.com/forum/#!forum/mithriljs), and [Stack Exchange](http://stackoverflow.com/search?tab=newest&q=mithril)**<br>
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
  '/:other': my404component
});
```

### What's next for Mithril?

Check out [#802](https://github.com/lhorie/mithril.js/issues/802) for a curated list of what is being discussed/developed for future Mithril additions.**A collection of extensions to vanilla Mithril that you might find useful.**


- [View Helpers](#view-helpers)
- [Component Helpers](#component-helpers)
- [Network Extensions](#network-extensions)
- [Database Connectivity](Community-Projects#databases)
- [Router Helpers](#router-helpers)
- [Events](#events)
- [Helpers for m.prop](#utilities-for-mprop)

***

## View Helpers

- [mithril-n](https://github.com/tomekwi/mithril-n) - raw DOM nodes in Mithril templates
- [Stephan Hoyer's collection of view helpers](https://gist.github.com/StephanHoyer/85068ae7b0a174216d00)

```js
m.withValue = function (callback) {
  return m.withAttr('value', callback)
}
```

## Component Helpers

### m.initComponent

This helper allows you to create an instance of a component and manage it yourself. Useful for when you want explicit control over your component's lifecycle, e.g. you want to control when your controller gets initialized.

```js
m.initComponent = function (component, defaultOptions, defaultContent) {
  var ctrl = new component.controller(options)

  ctrl.render = function (options, content) {
    return component.view(
      controller,
      options || defaultOptions,
      content || defaultContent)
  }

  return ctrl
}
```

Example use:

```js
var UserList = {
  controller: function () { /* ... */ },
  view: function () { /* ... */ }
}

var App = {
  controller: function () {
    this.userList = m.initComponent(UserList, {users: [ /* ... */ ]})
  },

  view: function (ctrl) {
    return m('.app', [
      m('h1', "My App"),
      ctrl.userList.render()
    ])
  }
}
```

## Network Extensions

Helpers that deal with AJAX requests and the like.

### m.deferred.resolve

This simple helper allows you to mock a promise with a successful value. Useful for AJAX cache layers and mocking server responses.

```js
m.deferred.resolve = function (value) {
  var deferred = m.deferred()
  deferred.resolve(value)
  return deferred.promise
}
```

### m.deferred.reject

This simple helper allows you to mock a rejected promise. Useful for mocking server responses.

```js
m.deferred.reject = function (value) {
  var deferred = m.deferred()
  deferred.reject(value)
  return deferred.promise
}
```

## Router Helpers

### Route Wrapper

```js
function Route(module, name) {
  return {
    controller: function() {
      // Do something generic like calling Google Analytics from here
      console.log("Router", name)
      return new module.controller()
    },

    view: module.view
  }
}

m.route(document.getElementById("page"), "/", {
    "/": Route(app, "app"),
    "/project/:id": Route(project, "project")
})
```

## Events

### Pub/Sub mixin

See this [gist](https://gist.github.com/webcss/98fba43578c2954dd5cb).

Utilizes the browser's event system. Useful in cases where you need communication between independent components. Registered events are automatically removed with onunload while preserving any pre-existing onunload handler.

```js
function eventsMixin(target) {	
  var subscriptions = []
  target.broadcast = function(type, payload) {
    document.dispatchEvent(new CustomEvent(type, {
      detail: payload,
      bubbles: true,
      cancelable: true
    }))
  }

  target.subscribe = function (type, callback, capture) {
    capture = !!capture
    subscriptions.push([type, callback, capture])
    document.addEventListener(type, callback, capture)
  }

  target.ignore = function(type, callback, capture) {
    capture = !!capture
    for (var i = 0; i < subscriptions; i++) {
      var sub = subscriptions[i]
      if (sub[0] === type && sub[1] === callback && sub[2] === capture) {
        subscriptions.splice(i, 1)
      }
    }

    document.removeEventListener(type, callback, capture)
  }

  // save a reference to a possible present unload method
  var savedUnload = target.onunload || null

  target.onunload = function () {
    for (var i = 0; i < subscriptions; i++) {
      document.removeEventListener.apply(document, subscriptions[i])
    }
    subscriptions = []
    if (savedUnload) savedUnload.call(target)
  }

  return target
}
```

Example Use:

```js
var obervableObject = eventsMixin({})

var component1 = {
  controller: function () {
    observable.subscribe('myFancyEvent', function (e) { /* ... */ })
    observable.broadcast('myOtherEvent', 'data')
  }
}

var component2 = {
  controller: function () {
    observable.subscribe('myOtherEvent', function (e) { /* ... */ })
    observable.broadcast('myFancyEvent', 'data')
  }
}
```

## Utilities for m.prop

### m.prop with change callback

Do something when an m.prop changes

```js
m.prop = (function (old) {
  return function (store, callback) {
    var wrapped = m.prop(store)
    if (!callback) return wrapped
    return function (value) {
      if (arguments.length) callback(value)
      return wrapped.apply(null, arguments)
    }
  }
})(m.prop);

// Example use
var myDomDestroyer = m.prop("", function () {
  // Mwahahaha!
  var head = document.getElementsByTagName("body")[0]
  head.parentElement.removeChild(head)

  var body = document.getElementsByTagName("body")[0]
  body.parentElement.removeChild(body)
})
```

### Redraw on m.prop update

```js
m.prop = (function (old) {
  return function (store) {
    var wrapped = old(store)
    return function (value) {
      var res = wrapped.apply(null, arguments)
      if (arguments.length) m.redraw()
      return res
    }
  }
})(m.prop);
```

### Replace m.prop with a POJO

m.prop is sometimes difficult to debug. [See this gist for a replacement](https://gist.github.com/mindeavor/0bf02f1f21c72de9fb49).## Welcome to the Mithril wiki!

**Here you will find links to useful resources, tools, and a few of the many projects that use Mithril.**

*Did you build something with Mithril? Share it here!*

**[Main Site](http://mithril.js.org) | [Getting Started](http://mithril.js.org/getting-started.html) | [API](http://mithril.js.org/mithril.html) | [Mithril Blog](http://lhorie.github.io/mithril-blog) | [Community](http://lhorie.github.io/mithril/community.html)**

### Community

- [Community Projects](./Community-Projects)
- [Jobs](./JOBS)
- [Who Uses Mithril](./Who-Uses-Mithril)
- [Reviews, Experiences, Use Cases, Performance](./Reviews-&-Experiences)
- [Recent Wiki Additions](https://github.com/lhorie/mithril.js/wiki/_history)

### Learn

- [Tutorials](./Tutorials-&-Videos-&-Slides)
- [Starter Kits](./Community-Projects#starter-kits)
- [Recipes and Snippets](./Recipes-and-Snippets)
- [Example Applications](./Example-Applications)
- [FAQ](./FAQ)

### Tools

- [Developer Tools](./Developer-Tools)
- [Testing](./Community-Projects#testing)
- [Helpers, Extensions, and Mixins](./Helpers-and-Extensions)
- [Components](./Components)

### Finding Answers

- Check out the [FAQ](./FAQ).
- Browse the [Recipes and Snippets](./Recipes-and-Snippets).
- Search Google: e.g. [`dependency injection site:lhorie.github.io OR site:mithril.js.org`](https://www.google.com/search?q=dependency+injection+site:lhorie.github.io+OR+site:mithril.js.org).
- Search [Stack Overflow](http://stackoverflow.com/search?tab=relevance&q=mithril%20%5bmithril.js%5d%20or%20%5bjavascript%5d)
- Search the [GitHub Issues](https://github.com/lhorie/mithril.js/search?q=dependency+injection&type=Issues&utf8=%E2%9C%93)
- Search on [Search & Recent Changes Topics](./@SEARCH-&-RECENT-CHANGES).
- Ask in [Google Groups](https://groups.google.com/forum/#!forum/mithriljs).
- Ask in [Gitter](https://gitter.im/lhorie/mithril.js).**Job openings where Mithril is mentioned as a requirement or a recommendation**
<BR>*If you are aware that a particular posting has been filled, please delete it*

***

- [The Muse](https://www.themuse.com/jobs/themuse/vp-of-engineering) - VP of Engineering
- [Human Design](http://humandesign.agency/) - Senior Web Developer [Twitter @beinghumanis](https://twitter.com/iammattnull/status/610537914045313024)
- [Looking for a JS developer interested in building a modern, responsive CMS](https://groups.google.com/forum/#!topic/mithriljs/jww4dqBh6Vc)
- [Yummly](http://www.jsco.re/4j55) - Front End Engineer
- [agency listing](http://www.agence-e.fr/developpeur/developpeur/developpeur-front-end/developpeur-front-end-mithril-js) - Front End Developer (in French)
- [Memrise](http://www.memrise.com/jobs/fullstack/) - Fullstack Software Engineer**Have a problem?**

- Check out the [FAQ](./FAQ).
- Check out the [Getting Started](http://mithril.js.org/getting-started.html) page.
- Check the pertinent section of [the API](http://mithril.js.org/mithril.html).
- Check out [Leo's excellent blog posts on Mithril](http://lhorie.github.io/mithril-blog).

Then come back here if you're still stuck.

***

## Table of Contents

- [Popular posts](#popular-posts) from [Leo's blog](http://lhorie.github.io/mithril-blog/)
- [Community Contributions](#community-contributions)
  - [Authentication](#authentication)
  - [Infinite Scroll](./Components#infinite-scroll)
  - [Drag-and-Drop](#drag-and-drop)
  - [Routing](#routing)
  - [Loading indicators](#loading-indicators)
  - [Animation](#animation) - also see [Animation](./Community-Projects#animation) section of Community Projects
  - [Mashups](#mashups) - Mithril integration with other technologies
  - [Misc](#miscellaneous)


## Popular posts from [Leo's blog](http://lhorie.github.io/mithril-blog/)

- [Layout helper](http://lhorie.github.io/mithril-blog/better-templates-with-fp.html) - Using higher order functions to create sub-templates
- [Module partial application](http://lhorie.github.io/mithril-blog/module-partial-application.html) - Use of sub-modules, partial application
- [Cache helper](http://lhorie.github.io/mithril-blog/piggybacking-requests-in-a-widgety-world.html) - Use of cache object to avoid duplication of m.requests
- [View language](http://lhorie.github.io/mithril-blog/extending-the-view-language.html) - Use of wrapper function for attribute transformers, handling event handler conflicts by monkeypatching
- [Mapping view models](http://lhorie.github.io/mithril-blog/mapping-view-models.html) - Use of view model, viewModel map, lazy map, separation UI state (application data) and domain data, Barney's animator function
- [CSS componentization](http://lhorie.github.io/mithril-blog/when-css-lets-you-down.html) - Use of transformer functions and recursive pattern matching for handling of CSS
- [Form handling](http://lhorie.github.io/mithril-blog/asymmetrical-data-bindings.html) - Use of data-binding helper function, bi-directional bindng, use of the browser's event delegation system
- [Table sorting](http://lhorie.github.io/mithril-blog/vanilla-table-sorting.html) - Table sorting helper, taking advantage of event-propagation
- [Dependency injection](http://lhorie.github.io/mithril-blog/just-what-the-doctor-prescribed.html) - Re-usable controllers, passing an 'options' argument to the controller
- [Wrapping m.request](http://lhorie.github.io/mithril-blog/wait-for-it.html) - How to show Loading icon before m.request completes, use of cache object, use of 'background: true'
- [Class and Models within Mithril controllers](http://lhorie.github.io/mithril-blog/prototypes-closures-and-the-zen-of-javascript-oop.html) - Closure-based approach or this.based approach, class  inheritance, private properties, lexical scoping, see also comments from Barney Carroll on use of factories, prototypal inheritance
- [Use of Third party libraries, animations](http://lhorie.github.io/mithril-blog/velocity-animations-in-mithril.html) - Use of `config` to handle real DOM elements and arbitrary DOM manipulation, use of helper function with `element, isInitialized, context`, example of`fadesIn` and `fadesOut`, running an arbitrary callback when an animation finishes.
- Another [example](https://gist.github.com/lhorie/07c61012aaa2f196c9d4) of using a third party libary (jQuery) and the `config` attribute to create a simple modal

## Community Contributions

### Authentication

- [User Authentication with tokens](https://gitter.im/lhorie/mithril.js?at=553b5129dcf9be9c3da2b498)
- [User Authentication with tokens 2](https://gitter.im/lhorie/mithril.js?at=55a39b2fadc533306a5d73f8)
- [Minimal Authentication](http://jsfiddle.net/iamjohnlong/7qcd4tak)
- [Authentication with conditional routing](https://gist.github.com/iamjohnlong/bf30a0bd32608fb7131f)
- [Authentication with conditional routing (Generalized, IE11+)](https://gist.github.com/impinball/2e1a78f24f1979f2b7eb)

### Routing

- [Basic routing example](http://jsbin.com/gonuvo/edit?js,output) - switch routes from component
- [Wildcard routes](https://gitter.im/lhorie/mithril.js?at=553bdd1763c55be30636a16b)
- [Simple router wrapper](https://gist.github.com/ArthurClemens/1b06a661c14bdb369f7c)
- [Unique routes for page with/without overlay](http://jsbin.com/zutisu/4/edit?html,js,output)
- [Persist controller between route changes](http://jsbin.com/jehumo/4/edit)
- [Sort Routes Logically](https://gist.github.com/maranomynet/b3070a9aa08219566508) 
- [Common header and footer on route change 1](http://jsfiddle.net/barney/7j4xgeye/)
- [Common header and footer on route change 2](http://jsfiddle.net/7j4xgeye/72/)
- [Route dispatcher](http://jsbin.com/zenolu/edit?js,output) - deal with variable and unknown/unfound 404 routes

### Model Patterns

- [A store-based model layer](https://gist.github.com/mindeavor/f7f88c1fe093159328a0)

### Drag-and-Drop

- [Integration with Dragula](http://codepen.io/henn1nk/pen/RWWrGo?editors=001)
- [Integration with Dragabilly](http://jsfiddle.net/barney/fog513ec/7/)

### Loading Indicators

- [Background AJAX Loading Indicator](https://gist.github.com/pelonpelon/06cfcb1d803e67f3f8cb)
- [Loading... spinner](http://jsbin.com/zuwime/1/edit?js,output)
- [Redraw after all m.requests are complete](http://jsbin.com/paluha/edit?js,output)

### SVG Charts and Mithril

- [Bar chart Example](http://jsfiddle.net/ramnathv/kmkL2gvr/6/) with D3.js
- [Scatter chart Example](http://jsfiddle.net/ramnathv/fzLazo6y/6/) with D3.js
- [Pie, Bar, Line & Scatter chart examples](http://codepen.io/bondifrench/pen/EVMQNL) with Paths-js

### Animation

- [Basic CSS animation](http://jsbin.com/radaze/4/edit?js,output)

### Mashups

- [Mithril + Meteor DDP](http://jsbin.com/kohifu/8/edit?html,js,output) Meteor's live data updating protocol

### Miscellaneous

- [Minimal inline MYSIWYG editor](http://codepen.io/henn1nk/pen/GpgZxK)
- [Angular-like data filtering on user input](http://jsfiddle.net/mindeavor/rpxwedje/)
- [Single component redraw](https://github.com/lhorie/mithril.js/pull/743)
- [Cursor Position](http://jsbin.com/mevuvi/1/edit?js,output) - uses config
- [Dropdowns (select boxes)](https://gist.github.com/pelonpelon/2fd055ec190cb49e37f4)
- [Flux for Mithril](https://gist.github.com/MattMcFarland/25fb4f0241530d2f421a) - mini howto guide
- [Tabs, jQuery integration](http://jsfiddle.net/f29gn25u/) with some animation
- [Mithril instance in an iFrame](https://github.com/lhorie/mithril.js/issues/698#issuecomment-116659355) - uses m.deps
- [Mithril ES6 Components](https://gist.github.com/tobscure/da3ddbadbc8c20891bb3) - gist using ES6 classes
- [Access controller instance from outer scope](http://jsbin.com/besicu/6/edit?html,js,output)
- [Sync 2 or more inputs](http://jsbin.com/dunagewudu/edit?html,js,output) - data binding
- [Date stored in model](http://jsbin.com/rujuxo/1/edit?js,output)
- [POST with a CORS XHR](https://gist.github.com/barneycarroll/6836bdb13f00048f920b) - Avoid preflight OPTIONS conflicts
- [onkeypress](https://gist.github.com/barneycarroll/31c1e305a37999a3473f) - onKey( 'enter', save ), etc
- [Execute multiple functions where one is expected](https://gist.github.com/barneycarroll/6671463fbe593b2bd8a8) - Useful for event handling. See comments for use case.
- [Component inheritance](https://gist.github.com/pelonpelon/bd07b3b76ce70b580639)
- [Different views](http://jsfiddle.net/537r54b5/7/) - Main showing 3 different views avoiding re-initialization of object and data
- [Unicode, whitespace, and HTML entities in Mithril views](https://gist.github.com/pelonpelon/e4740d2337d4f81cd0f0) - beyond the basic use of `m.trust()`
- [Multi-Tenancy example](https://gist.github.com/pelonpelon/46e7f61fc6ad78844710)
- [Multi-tenancy with component support](https://gist.github.com/dhinesh03/4408820e78d14738f979) - running multiple independently rendered modules
- [Pagination](http://jsbin.com/reveno/2/edit?js,output) - while maintaining data through route changes
- [Click list item to remove](http://jsfiddle.net/ciscoheat/dkyc0ryc/) - Uses GreenSock (GSAP) animation to fade
- [Form validation example](http://codepen.io/dontwork/pen/dYdOgo) - with Parsley, use of Regex in validation**Reviews and Experiences using the Mithril framework found on the internets**

***

- [Using RxJS with Mithril - Eric Ponto](http://www.ericponto.com/blog/2015/05/31/rxjs-and-mithril/)

- [Flarum front end](http://tobyzerner.com/mithril/) - Switch from Ember to Mithril - "Mithril is a breath of fresh air"

- [Interview about using Mithril.js](https://medium.com/@bjmfactory/mithril-js-interview-with-gilbert-425f4a28c415) - A long-time web developer describes how Mithril fits into his seven year history of front end JavaScript.

- [Mithril vs. Angular and React](https://medium.com/@l1ambda/mithril-vs-angular-vs-react-d0d659c24bae) - A user experience

##Performance
***Take these with a grain of salt***

- [Large Dataset](https://insin.github.io/ui-lib-samples/large-datasets/) - Mithril vs Angular vs React vs Riot### Please refer to [Recipes and Snippets](Recipes-and-Snippets)
**This page will be disappearing soon.**- [Leo Horie's Blog Entries](http://lhorie.github.io/mithril-blog/) - A compendium of wisdom from a consummate professional

- Talk at Duolingo [audio](https://drive.google.com/file/d/0B02kdGzJ7gxANVZEc0lSQUNUY1k/view?usp=sharing) / [slides](http://lhorie.github.io/mithril-presentation-duolingo/)

- Mithril.js: A Tutorial Introduction
  - [Part 1 (basics)](http://gilbert.ghost.io/mithril-js-tutorial-1/)
  - [Part 2 (nested components)](http://gilbert.ghost.io/mithril-js-tutorial-2/)

- [Dave's guide to Mithril.js](http://ratfactor.com/daves-guide-to-mithril-js?/shire)

- [Quick start guide for any node-based SPA with Mithril](http://jonatan.nilsson.is/quick-start-guide-for-any-node-based-spa-with-mithril/)

- [Mithril as a Game Engine](https://github.com/JoshGalvin/techdocs/blob/master/mithril-for-gaming.md)

- [Introductory Slideshow](http://www.slideshare.net/ShoyoKyo/js-framework-mithril) - in Japanese, but Mithril code clear

- [(Youtube) Let's Code - Building a chat app](https://www.youtube.com/watch?v=8Pzqxla9u1s) - Mithril integration  in lessons 5 and 6 (backend, socket.io, ui)


- [(Youtube) Mithril Intro at rvk.js meetup](https://www.youtube.com/watch?v=J-zTZtFdjFw) - includes online examples and slides

- [Talk with Slides to fork](https://github.com/StephanHoyer/mithril-talk) to introduce mithril to you local meetup

- [Intro - Slides](http://slides.com/einarnordfjord/deck#/) - (@nordfjord)

- [Flux for Mithril](https://gist.github.com/MattMcFarland/25fb4f0241530d2f421a) - mini-howto guide

- [Slides](http://slides.com/bondifrench/mithril-js) from my presentation at [@campjs](http://campjs.com/)
[Guild Wars 2](https://guildwars2.com) - Guild Wars 2 is using Mithril to power its in-game marketplace

[Lichess.org](http://Lichess.org) - The second largest chess website in the world (and mobile app) with over 1.4 million page views a day. There's open source code available in its [main site repo](https://github.com/ornicar/lila), its [board engine repo](https://github.com/ornicar/chessground) (Chessground), and [mobile app repo](https://github.com/veloce/lichobile) (Lichobile).

[Techwalla](https://techwalla.com) - Tech reviews you can trust: Techwalla cuts through the noise with a single metascore and purchase recommendation based on reviews from around the web. The entire front end is Mithril powered and we are using mithril-node-render on the backend for server side rendering.

[90min.com](http://90min.com) - "After 3 intensive months, we deployed to production today our new front-end layer which is built upon Mithril and flux. For now, we are using it only for our post pages, though we plan to use it for other pages as well. Currently we have 27M unique users a month, so it may be one of the largest sites using Mithril" - Ron Schwartz

[IconFinder](http://iconfinder.com) - IconFinder uses Mithril for its more complex user interfaces, such as sales analytics.

[Memrise](https://memrise.com) - Memrise is an online learning platform for languages. We have been using mithril on various parts of our web application as well as internal content creation tools.

[Mashape](http://mashape.com) - Mashape is rebuilding the frontend of apianalytics.com w/ Mithril

[Flarum.org](http://flarum.org) - Flarum - a new generation forum software - used to Mithril to [replace its Ember-based frontend](http://tobyzerner.com/mithril/) and got noticeable performance and maintainability improvements

[Curate Science](http://www.curatescience.org.s3-website-us-east-1.amazonaws.com/#/login)

[Fusion TV](http://fusion.net/show/the-chris-gethard-show/) - The Chris Gethard Show website is a Mithril web app embedded into a Wordpress site

[Apcera](http://www.apcera.com) - Apcera uses Mithril to power the web-based UI for their Hybrid Cloud OS.

[RacingExtinction.com](http://RacingExtinction.com) - Racing Extinction is a documentary about the extinction of species by Oscar-winning director Louie Psihoyos, who directed the documentary The Cove. Racing Extinction premiered at the 2015 Sundance Film Festival and was picked up by Discovery Channel shortly after.

[Melpa.org](http://melpa.org/#/) - Milkypostman's Emacs Lisp Package Archive is an early adopter that ported its codebase from Angular to Mithril

[Klick.com](https://genome.klick.com) - Klick is the largest digital pharma marketing agency in North America. It uses Mithril in its intranet system, [Genome](https://www.klick.com/health/announcements/klick-health-intranet-named-one-of-worlds-top-10-for-2015/)

[RuneAudio.com](http://www.runeaudio.com/) - music player software for embedded hardware devices

[KopaApp](https://github.com/kopa-app/kopa) - A lightweight Kanban tool for Github and Gitlab collaboration

[Mailchimp Sync plugin for Wordpress](https://wordpress.org/plugins/mailchimp-sync/)

[Jarvis v2](https://github.com/martinp/jarvis2) - A dashboard framework designed to run on the Raspberry Pi. Featuring live-updating widgets using server-sent events. Can be easily extended to fit one's specific needs.
Server-side framework written in Python and all the widgets are written with Mithril.

[ListKit](http://listkit.co/) - Public list share - [Github](https://github.com/ninive/listkit)

[EquityEats](https://www.equityeats.com) - equity crowdfunding platform for restaurants and bars.

[ArenaNet](https://register.arena.net/) - online registration (buried in scripts.e9b4ae10.js)

[DSTLLRY&Co.](http://www.dstllry.co/) - Blog from Matt Keas, (using older Mithril v0.1.30) integrating pace.js(progress bar), showdown.js (for markdown) and Disqus (for blog comments) - [github repository](https://github.com/matthiasak/dstllry.co)

[Geut Studio](http://geutstudio.com) - Each layer of the logo is created with Mithril Components and animated with VelocityJS.

[Spanish Level Test for Android](https://play.google.com/store/apps/details?id=com.listenandlearn.spanishleveltest) - An educational spanish level test created with Mithril v2.1(next)

[Mail Developer](https://maildeveloper.com/demo) - HTML email editor.

[Abyss](https://abyss.online) - EPHEMERAL GROUP MESSAGING AND FILE SHARING

[Skunktime](http://skunktime.com/) - App to find what's open late at night in Thunder bay, Ontario

[NarraFirma](https://narrafirma.com/) - NarraFirma is a FOSS multi-user webapp with about forty virtual pages that is a companion to a Creative-Commons-licensed 700 page textbook called "Working with Stories in Your Community or Organization" (by one of the webapp authors). The webapp leads people step-by-step through a complex process called "Participatory Narrative Inquiry" that supports collective sensemaking about issues of importance to the community. The webapp was year-long labor of love by a wife/husband team (Cynthia Kurtz who did most of the application design based on her book / Paul Fernhout who did most of the coding and architecture). The webapp was first developed about three-quarters of the way towards completion in JavaScript and Dojo/Dijit/dgrid/GFX and then refactored into TypeScript and Mithril and D3 to make further development and maintenance easier (the git repository has over 3000 commits). The app can be hosted either as a WordPress plugin or as a Node.js app, where both backends support a custom triplestore architecture that the webapp clients communicate with via messages that cause Mithril updates in the clients. NarraFirma can be installed in a WordPress site with just a couple clicks via WordPress.org. The WordPress admin GUI also uses Mithril. Several pages of the webapp display interactive statistical graphs and interactive clustering diagrams using D3 code which is wrapped in Mithril. The webapp has a general purpose "grid with item panel" in Mithril as well as several other custom widgets (under webapp/source/applicationWidgets) which are composed into virtual pages defined by specification files using a panel builder approach. Source code is available under the GPLv2 or later on GitHub [here](https://github.com/pdfernhout/narrafirma). The main site also hosts an example project to play with.