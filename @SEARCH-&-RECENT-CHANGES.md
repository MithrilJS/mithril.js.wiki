Last Update: 151109
## The entire wiki catted together for easy searching
## (not so good for reading)
<br />
***

## RECENT ADDITIONS
####(or see [complete history](https://github.com/lhorie/mithril.js/wiki/_history))


commit 99296497be7a55e66a23308eb5cf2c3ab0a6ea07
Author: Isiah Meadows <impinball@gmail.com>
Date:   Sun Nov 8 14:32:17 2015 -0500

    Add m-iso

commit 57e2d6f84a913710ae00d71a8bcbad2b2544c834
Author: MakiBM <mdesign.grunge@gmail.com>
Date:   Fri Nov 6 13:13:56 2015 +0200

    Addition of mithril-starter-kit

commit 6ea9d41891e564edb8df8317c3f9c058d790f1e3
Author: Dominik Dumaine <d_dumaine@yahoo.com>
Date:   Sat Oct 31 14:33:36 2015 +1100

    Deleting redundant dstllry entry

commit c1837a09fc2c1eefca5c43c36a6560aa4a5b573c
Author: Dominik Dumaine <d_dumaine@yahoo.com>
Date:   Sat Oct 31 14:31:08 2015 +1100

    Adding skunktime


## THE ENTIRE WIKI

**Here you will find a list of projects created by Mithril users. Feel free to contribute.**<br>
*Smaller code snippets can be found in [Recipes and Snippets](./Recipes-and-Snippets)*

***

- [Starter Kits](./Developer-Tools#starter-kits)
- [Precompilers](#precompilers) -(preprocessors) JS • MSX • CSS 
- [CSS Styles](#styles) - for CSS animations see next section
- [Theming](#theming) - bootstrap, polymer, material design components/themes
- [Animation](#animation) - also see [Animation](./Recipes-and-Snippets#animation) section in Recipes and Snippets
- [Routing](#routing)
- [Custom events](#custom-events) - incl.Pub/Sub - also see [here](./Helpers-and-Extensions#events)
- [Testing](#testing)
- [Isomorphism](#isomorphism) (server-side javascript)
- [Database Connectivity](#databases)
- [I18N](#i18n) - translation
- [Components](https://github.com/lhorie/mithril.js/wiki/Components)
- [Storage](#storage)
- [User Interface](#user-interface)
- [Miscellaneous](#miscellaneous)
  - [Dependency Injection](#di)
  - [Bi-directional bindings](#bidi)
  - [Firebase integration](#firebase)
  - [Composable Apps](https://github.com/kopa-app/mithril-app)
- [Example Applications](./Example-Applications) - with code
- [Pro Tips](#pro-tips)
- [Forks](#forks)
- [Uncategorized](#uncategorized)
- [LAB](#lab-experiments) - experiments that may lead to future projects

### Styles

- [messed-up-style](https://github.com/winterland1989/mss) - write modular, composable CSS in a functional way with pure javascript.

### Theming

- [mithril-bootstrap](https://github.com/ng-vu/mithril-bootstrap) - a lot of work has been done porting bootstrap to Mithril but the project is still in development.

- [Polythene](http://polythene.js.org/) - Polymer inspired modular implementation of Material Design

- [mithril-mdl](https://github.com/PaulAvery/node-mithril-mdl) - Material Design Lite components

- [Mithril Material Design Icons](https://github.com/ArthurClemens/mithril-material-design-icons) - Material Design SVG icons as Mithril elements

### Routing

- [Mithril-Router](https://github.com/Nijikokun/mithril-router) - Django style router for Mithril.js

- [Mithril-ui-router](https://github.com/kawan16/mithril-ui-router) - a state-based routing system for Mithril in a similar way than ui-router for Angular.js

- [Moria](https://github.com/gitter-badger/moria) - a routing system for Mithril

- [Very simple router wrapper](https://gist.github.com/ArthurClemens/1b06a661c14bdb369f7c) to perform some action on route changes, for example call analytics

### Animation

- [mithril.animate](http://jsguy.github.io/mithril.animate/) A tiny library that allows you to declaratively bind CSS3 transition and transform animations to your Mithril elements via model properties. *UPDATE:* Now it's easier to add animations, and I've added keyframe animations: http://jsguy.github.io/mithril.animate/#Using_a_keyframe_binding

- [animator.js](https://gist.github.com/barneycarroll/c69fbe0786e37c941baf) A factory for decorating Mithril modules / views / elements with incoming and outgoing animations.

- [mithril-transition](https://github.com/geut/mithril-transition) A lightweight library for Mithril to create your own custom transitions based on the lifecycle of your components. ~~[DEMO](https://jsfiddle.net/tinchoz49/4vqwjehk/)~~ [Improved DEMO](http://jsfiddle.net/tinchoz49/ckounhoz/)

### Custom Events

- [Mithril-touch](https://gist.github.com/webcss/debc7b60451f2ad2af41) - handle touch and mouse events evenly with Mithril. Supports tap, dbltap, taphold (longpress), swipeleft, swiperight, swipeup, swipedown.

- [eventsMixin](https://gist.github.com/webcss/98fba43578c2954dd5cb#file-eventsmixin-js) - eventsMixin for Mithril for pain-free cross-component communication. Uses browser DOM events. Registered events are automatically removed on unload of component controller.

- [PubSub mixin](https://gist.github.com/webcss/98fba43578c2954dd5cb#file-eventsmixin-js) - uses custom events

- [PubSub](https://gist.github.com/jakobdamjensen/c63f179023556ef68ac4) - utilizes the browser eventsystem - communication between components

- [mithril.bindings with pub/sub](https://github.com/jsguy/mithril.bindings) Succinct `bi-directional bindings` with pub/sub and the ability to create custom bindings.


### Testing

- [mithril-query](https://github.com/StephanHoyer/mithril-query) A virtual Dom querying library to make traversal of templates easier for testing.

### Isomorphism

- [mithril-node-render](https://github.com/StephanHoyer/mithril-node-render) A node renderer that converts Mithril views to HTML on server side ([example usage](https://github.com/StephanHoyer/mithril-isomorphic-example))

- [misojs](https://github.com/jsguy/misojs): MIthril [iSOmorphic](https://groups.google.com/forum/#!topic/mithriljs/pxpj2MMIRYs) JavaScript framework

- [Another attempt](https://github.com/Satyam/mithril-isomorphic) at making Mithril work both [on the client and the server](https://gist.github.com/StephanHoyer/bddccd9e159828867d2a)

- see jade-mithrilier under [Templating](./Community-Projects#templating)

- [m-iso](https://github.com/impinball/m-iso) A server side utility to generate HTML and XML fragments as well as full documents and web pages, along with ports of many of Mithril's other features. It can also work on the client with Browserify, Webpack, and friends.

### Databases

[Mithril Postrest](https://github.com/catarse/mithril.postgrest) - Help you authenticating in a PostgREST server

### I18N Translation

- [Mithril-translate](https://github.com/kawan16/mithril-translate) - i18n for your Mithril applications

- [translate.js](https://github.com/StephanHoyer/translate.js) - i18n translations with support for placeholders and multiple plural forms

- [Example in production](https://github.com/flarum/core/blob/master/js/lib/Translator.js)

### Storage

- [Mithril-storage](https://github.com/kawan16/mithril-storage) - A storage library for your Mithril applications (cookies, localStorage, sessionStorage, in-memory). 


### User Interface

- [Mithril Pagination](https://github.com/PebbleRoad/mithril.paginate) - A Pagination component
- [Mithril Slider](https://github.com/ArthurClemens/mithril-slider) - Content slider for Mithril
- [Mithril Page Slider](https://github.com/ArthurClemens/mithril-page-slider) - Page slider for Mithril
- [SVG icon example](https://www.snip2code.com/Snippet/196199/SVG-Icons-with-mithril-js) - Read about [SVG in the documentation](http://lhorie.github.io/mithril/mithril.html#svg)
- [MMSVG - Mithril-ified SVG icons](https://github.com/ArthurClemens/mmsvg) - to `require` SVG icons in JS code


### Miscellaneous

<a name="di"></a>
- [mithril-di](https://github.com/ilsenem/mithril-di) - a small utility tool to enable `dependency injection` ([usage example](https://github.com/ilsenem/mithril-todo))

<a name="bidi"></a>
- [mithril.bindings](https://github.com/jsguy/mithril.bindings) Succinct `bi-directional bindings` with pub/sub and the ability to create custom bindings.

- [bidi.js by Barney Carroll](https://gist.github.com/barneycarroll/5b027897c6f07f131609) Component with `bi-directional bindings`. Can be used as extension to Mithril view language by patching m() [bidi example](http://jsfiddle.net/barney/g3zudyd3/) Uses the modulator extension.

<a name="firebase"></a>
- [m.firebase](https://gist.github.com/webcss/5d59d15fb07204c7d732#file-m-firebase-js) - use `firebase` in conjunction with Mithril.

- [Mithril.Elements](https://github.com/philtoms/mithril.elements) - composable custom element types for Mithril

- [Modulator](https://gist.github.com/barneycarroll/0e3c1b9811b47c012b13) - an alternative to `m.component` with a focus on precise controller identity, without mandating unique DOM elements per component

- [Superflux](https://github.com/dvcolgan/superflux), an opinionated model layer for Mithril based on Flux

- [Mithril Solr](https://github.com/PebbleRoad/mithril-solr) - A Front-end Interface to Solr

## Pro Tips

- [Naming, wrapping m.request, wrapping a layout, coding style for controllers to avoid 'this'](https://codereview.stackexchange.com/questions/68447/basic-singlepage-blog-application/68465#68465?newreg=bbe617310ffb4c11b7ecb832a8d6d625) Leo comments on StackExchange

## Forks

- [mReact, React like rendering library built on top of mithril's rendering engine](https://github.com/ybybzj/m-react)

## Uncategorized

- Proposals for event delegation/capturing ([1](https://groups.google.com/d/msg/mithriljs/EHBD2cHDiY8/ZfsiLdXBYwUJ), [2](https://gist.github.com/barneycarroll/16cdf52722f6addbdcd9), [3](https://www.npmjs.com/package/delegated))

- [Finite State Machine (FSM)](https://gist.github.com/pelonpelon/aad56813a99946d64f38)

## Lab experiments

- [MALT - Flux Experiments with alt.js](https://github.com/Satyam/malt)
- [mithril-objectify](https://github.com/tivac/mithril-objectify/) - Optimize m() calls into simple JS objects via API, CLI, or Browserify
- [arkenstone](https://github.com/barneycarroll/arkenstone) - Powerful and flexible componentization for Mithril**LINKS to Mithril component examples** 
<BR>*Some of these code samples were developed with the old module pattern (pre 0.2.0). It shouldn't be difficult to convert them to the current component architecture*<br>
**If you can't find it here, try the [Recipes-and-Snippets](Recipes-and-Snippets) page.**


***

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

- [childA -> childB](http://jsbin.com/fehiqu/edit?js,output) - coffeescript (click language dropdown to convert to JS) - Also see this [Discussion](http://stackoverflow.com/questions/33425274/forcing-a-component-to-redraw-from-a-different-component-in-mithril-js/33425952#33425952)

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

### Infinite Scroll

- [Infinite Scroll](https://github.com/ArthurClemens/mithril-infinite) - Infinite scroll for Mithril (ArthurClemens)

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

- [basic tooltip](https://gist.github.com/StephanHoyer/640fa4cb29eaa9d45b78) - always appears below

- [Tooltips](http://jsfiddle.net/up27xn2v/8/)

### Twitter

- Post to Twitter [ [javascript](http://jsbin.com/zeselo/edit?js,output) ] [ [coffeescript](http://jsbin.com/mihuja/edit?js,output) ]

### Misc

- [sm-table](https://github.com/pinguxx/sm-table) -- semantic-ui data table widget with optional [pagination](https://github.com/pinguxx/sm-pagination)

- [Nested Components](http://jsbin.com/yabuwa/edit?html,js,output) - DEPRECATED. USE MODERN COMPONENTS

- [Video chooser/player](http://jsfiddle.net/up2nv7Lm/) + example of paging a long list

- [Starter Kits](#starter-kits)
- [Precompilers](#precompilers) - (preprocessors) JS • MSX • CSS 
- [Livereload gulp plugin](https://github.com/AlexeyGrishin/gulp-livereload-mithril) - livereload for JS files ([demo](https://github.com/AlexeyGrishin/live-reload-mithril-demo))
- [Mithril with Amok](https://gist.github.com/barneycarroll/de16bdff255344873439) - Amok offers live editing of running JS scripts [VIDEO DEMO](https://www.youtube.com/watch?v=J_03XPotBoQ)
- Sublime Text shortcuts - [sublime package](https://packagecontrol.io/packages/Mithrilizer) or add [json file](https://gist.github.com/Bondifrench/5fab0beeddb901ddcea1) to User packages

### Starter Kits

- [mithril-starter-kit](https://github.com/MakiBM/mithril-starter-kit) - Functional, test driven and modern js toolset for building webapps

- [mithril-rails](https://github.com/mrsweaters/mithril-rails) - a Rails gem that includes MSX

- [mithril boilerplate](https://github.com/velveteer/mithril-boilerplate) - A setup to get up and running with Mithril in an NodeJS environment. Includes LESS.

- [another mithril boilerplate](https://github.com/ng-vu/mithril-boilerplate) - Another setup to get up and running with Mithril in NodeJS. Includes MSX, LESS and Bootstrap.

- [mithril coffee starter](https://github.com/Whoaa512/mithril-coffee-gulp-seed) Basic setup for Mithril with CoffeeScript, Browserify, LESS, and Bootstrap out of the box.

- [mithril-hx](https://github.com/ciscoheat/mithril-hx) Mithril for the modern cross-platform language [Haxe](http://haxe.org).

- [mithril-quickstart](https://github.com/konsumer/mithril-quickstart) Quick start with NodeJs, Express, themable using bootswatch, authentication using JWT+bcrypt+mongodb and in-memory dev mongodb

- [node-catapult](https://github.com/mindeavor/node-catapult) - A minimal starter project that includes express, browserify, and Mithril. Built for ease of extension for your own needs.

- [Basic todo, with babel and msx](https://github.com/kolodny/mithril-todo-msx)

- [generator-mithril-webpack](https://www.npmjs.com/package/generator-mithril-webpack) - Yeoman generator for Mithril.js applications utililizing ES6 and WebPack

- [Mixed MVC framework - Mithril.js Controller,View + Backbone Event,Model,Collection](https://github.com/y0ke/MithrilBackboneMVC)

- [jspm-mithril](https://github.com/capaj/jspm-mithril) - Mithril.js boilerplate with hot reloading modules: standard, jsdom, husky, grunt, chai

- [Mithril-Redux Starter](https://github.com/bmartel/mithril-redux-starter-webpack) - uses webpack

- [Mithril-Redux Starter](https://github.com/mijime/mithril-redux-starter-hmr) - uses Browserfy-hmr (hot model replacement)

### Precompilers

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
m.route( m.route() )
```**A collection of extensions to vanilla Mithril that you might find useful.**


- [View Helpers](#view-helpers)
- [Component Helpers](#component-helpers)
- [Network Extensions](#network-extensions)
- [Database Connectivity](Community-Projects#databases)
- [Router Helpers](#router-helpers)
- [Events](#events)
- [Inline Editor](http://codepen.io/henn1nk/pen/GpgZxK) - minimal Mithril based WYSIWYG
- [m.prop with callback](#mprop-with-callback) - do something when set/get
- [redraw on m.prop update](#redraw-on-mprop-update)
- [replace m.prop with POJO](https://gist.github.com/mindeavor/0bf02f1f21c72de9fb49) - m.prop is difficult to debug

***

## View Helpers
- [mithril-n](https://github.com/tomekwi/mithril-n) - pure DOM nodes in Mithril templates
- [Stephan Hoyer's collection of view helpers](https://gist.github.com/StephanHoyer/85068ae7b0a174216d00)

```javascript
m.withValue = function (callback) {
  return m.withAttr('value', callback)
}
```

## Component Helpers

#### m.initComponent

This helper allows you to create an instance of a component and manage it yourself. Useful for when you want explicit control over your component's lifecycle, e.g. you want to control when your controller gets initialized.

```javascript
m.initComponent = function (component, options, content) {
  var controller = new component.controller(options)
  controller.render = function (options2, content2) {
    return component.view(controller, options2 || options, content2 || content)
  }
  return controller
}
```

Example use:

```javascript
var UserList = {
  controller: function () { ... }
  view: function () { ... }
}
var App = {
  controller: function () {
    var ctrl = this
    ctrl.userList = m.initComponent(UserList, { users: [...] })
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

#### m.deferred.resolve

This simple helper allows you to mock a promise with a successful value. Useful for AJAX cache layers and mocking server responses.

```javascript
m.deferred.resolve = function (value) {
  var deferred = m.deferred()
  deferred.resolve(value)
  return deferred.promise
}
```

#### m.deferred.reject

This simple helper allows you to mock a rejected promise. Useful for mocking server responses.

```javascript
m.deferred.reject = function (value) {
  var deferred = m.deferred()
  deferred.reject(value)
  return deferred.promise
}
```

## Router Helpers

#### Router Wrapper

```javascript
var Router = function(module, name) {
    return {
        controller: function() {
        	// Do something generic like calling Google Analytics from here
        	console.log("Router", name);
            return new module.controller();
        },
        view: module.view
    };
};

m.route(document.getElementById("page"), "/", {
    "/": Router(app, "app"),
    "/project/:id": Router(project, "project")
});
```
## Events

#### Pub/Sub mixin - [gist](https://gist.github.com/webcss/98fba43578c2954dd5cb)

Utilizes the browser eventsystem
Usefull in cases where you need communication between independent components
Registered events are automatically removed onunload with preserving any other onunload handler

```javascript
var eventsMixin = function(target) {
	
	var _subscriptions = [];

    target.broadcast = function(type, payload) {
        var ev = new CustomEvent(type, {
            detail: payload,
            bubbles: true,
            cancelable: true
        });
        document.dispatchEvent(ev);
    };

    target.subscribe = function(type, callback, capture) {
    	_subscriptions.push([type, callback, capture]);
        document.addEventListener(type, callback, capture || false);
    };

    target.ignore = function(type, callback, capture) {
        _subscriptions.splice(_subscriptions.indexOf([type, callback, capture]), 1);
        document.removeEventListener(type, callback, capture || false);
    };

	// save a reference to a possible present unload method
	var _savedUnload = (target.onunload)? target.onunload : null;
	
	target.onunload = function() {
		while (_subscriptions.length) {
			document.removeEventListener.apply(document, _subscriptions.pop());
		}
		_savedUnload && _savedUnload();
	};

	return target;
};
```
Example Use:
```javascript
var obervableObject = eventsMixin({});

var component1 = {
  controller: function(){
    observable.subscribe('myFancyEvent',function(e) {
      
    });
    
    observable.broadcast('myOtherEvent', 'data');
  }
}

var component2 = {
  controller: function(){
    observable.subscribe('myOtherEvent',function(e) {
      
    });
    
    observable.broadcast('myFancyEvent', 'data');
  }
}
```
## m.prop with callback

```javascript
var propCallback = function(store, callback){
  return function(value){
    if(arguments.length){
      callback(value);
      store = value;
    }
   return store;
  }
};

//which could then be use like so:
myDomDestroyer = propCallback('', function(){
  //destroy DOM
});
```

## redraw on m.prop update
```
m.prop = function( value ){
    return function( input ){
        if( arguments.length ){
            value = input

            m.redraw()
        }

        return value
    }
}
```
## Welcome to the Mithril wiki!

##### Here you will find links to useful resources, tools and a few of the many projects that use Mithril.

_Did you build something with Mithril? Share it here!_

**[Main site](http://lhorie.github.io/mithril/index.html) | [Guide](http://lhorie.github.io/mithril/getting-started.html) | [API](http://lhorie.github.io/mithril/mithril.html) | [Learn Mithril](http://lhorie.github.io/mithril-blog) | [Community](http://lhorie.github.io/mithril/community.html)**

- [Community Projects](./Community-Projects)
- [JOBS](./JOBS)
<br><br>
- [Tutorials](./Tutorials-&-Videos-&-Slides)
- [Starter Kits](./Community-Projects#starter-kits)
- [Example Applications](./Example-Applications) - apps to study and emulate
- [Developer Tools](./Developer-Tools)
- [Testing](./Community-Projects#testing)
<br><br>
- [Recipes and Snippets](./Recipes-and-Snippets)
- [Helpers, Extensions, Mixins](./Helpers-and-Extensions)
- [Reusable Components](./Components)
<br><br>
- [Who Uses Mithril](./Who-Uses-Mithril)
- [Reviews, Experiences, Use Cases, Performance](./Reviews-&-Experiences)
- [FAQ](./FAQ)

### Finding Answers

- Do a local search on the [All Topics](./All-Topics-::-for-searching) page of the wiki
- Browse the [Recipes and Snippets](./Recipes-and-Snippets) wiki page
- Search Google: ex: [`dependency injection site:lhorie.github.io/`](https://www.google.com/search?q=dependency+injection+site%3Amithril.js.org&oq=dependency+injection+site%3Amithril.js.org&aqs=chrome..69i57.16109j0j7&sourceid=chrome&es_sm=119&ie=UTF-8#safe=off&q=dependency+injection+site:lhorie.github.io%2F)
- Search [StackOverflow](http://stackoverflow.com/search?tab=relevance&q=mithril%20%5bmithril.js%5d%20or%20%5bjavascript%5d)
- Search the [Github Repository](https://github.com/lhorie/mithril.js/search?q=dependency+injection&type=Issues&utf8=%E2%9C%93)
- Check the [FAQ](./FAQ)
- Ask in the [Google Group](https://groups.google.com/forum/#!forum/mithriljs)
- Ask in the [Gitter Chat Room](https://gitter.im/lhorie/mithril.js)**Job openings where Mithril is mentioned as a requirement or a recommendation**
<BR>*If you are aware that a particular posting has been filled, please delete it*

***

- [The Muse](https://www.themuse.com/jobs/themuse/vp-of-engineering) - VP of Engineering
- [Human Design](http://humandesign.agency/) - Senior Web Developer [Twitter @beinghumanis](https://twitter.com/iammattnull/status/610537914045313024)
- [Looking for a JS developer interested in building a modern, responsive CMS](https://groups.google.com/forum/#!topic/mithriljs/jww4dqBh6Vc)
- [Yummly](http://www.jsco.re/4j55) - Front End Engineer
- [agency listing](http://www.agence-e.fr/developpeur/developpeur/developpeur-front-end/developpeur-front-end-mithril-js) - Front End Developer (in French)**Have a problem?<br />
Look over [the docs](http://lhorie.github.io/mithril-blog/),<br />
Check the pertinent section of [the API](http://lhorie.github.io/mithril/mithril.html),<br />
Scour [Leo's excellent blog posts](http://lhorie.github.io/mithril-blog/).<br />
See if your question is answered in [the FAQ](./FAQ)**

**Then come back here if you're still stuck.**

***

- [Popular posts](#popular-posts) from Leo's [blog](http://lhorie.github.io/mithril-blog/)
- [Community Contributions](#community-contributions)
  - [Authentication](#authentication)
  - [Infinite Scroll](./Components#infinite-scroll)
  - [Drag-and-Drop](#drag-and-drop)
  - [Routing](#routing)
  - [Loading indicators](#loading-indicators)
  - [Animation](#animation) - also see [Animation](./Community-Projects#animation) section of Community Projects
  - [Mashups](#mashups) - Mithril integration with other technologies
  - [Misc](#misc)


### Popular posts from Leo's [blog](http://lhorie.github.io/mithril-blog/)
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


### Community Contributions

#### Authentication
- [User Authentication with tokens](https://gitter.im/lhorie/mithril.js?at=553b5129dcf9be9c3da2b498)
- [User Authentication with tokens 2](https://gitter.im/lhorie/mithril.js?at=55a39b2fadc533306a5d73f8)
- [Minimal Authentication](http://jsfiddle.net/iamjohnlong/7qcd4tak)
- [Authentication with conditional routing](https://gist.github.com/iamjohnlong/bf30a0bd32608fb7131f)
- [Authentication with conditional routing (Generalized, IE11+)](https://gist.github.com/impinball/2e1a78f24f1979f2b7eb)

#### Routing
- [Basic routing example](http://jsbin.com/gonuvo/edit?js,output) - switch routes from component
- [Wildcard routes](https://gitter.im/lhorie/mithril.js?at=553bdd1763c55be30636a16b)
- [Simple router wrapper](https://gist.github.com/ArthurClemens/1b06a661c14bdb369f7c)
- [Unique routes for page with/without overlay](http://jsbin.com/zutisu/4/edit?html,js,output)
- [Persist controller between route changes](http://jsbin.com/jehumo/4/edit)
- [Sort Routes Logically](https://gist.github.com/maranomynet/b3070a9aa08219566508) 
- [Common header and footer on route change 1](http://jsfiddle.net/barney/7j4xgeye/)
- [Common header and footer on route change 2](http://jsfiddle.net/7j4xgeye/72/)
- [Route dispatcher](http://jsbin.com/zenolu/edit?js,output) - deal with variable and unknown/unfound 404 routes

#### Model Patterns

- [A store-based model layer](https://gist.github.com/mindeavor/f7f88c1fe093159328a0)

#### Drag-and-Drop

- [Integration with Dragula](http://codepen.io/henn1nk/pen/RWWrGo?editors=001)
- [Integration with Dragabilly](http://jsfiddle.net/barney/fog513ec/7/)

#### Loading Indicators
- [Background AJAX Loading Indicator](https://gist.github.com/pelonpelon/06cfcb1d803e67f3f8cb)
- [Loading... spinner](http://jsbin.com/zuwime/1/edit?js,output)
- [Redraw after all m.requests are complete](http://jsbin.com/paluha/edit?js,output)

#### Animation
- [Basic CSS animation](http://jsbin.com/radaze/4/edit?js,output)


#### Mashups
- [mithril + meteor DDP](http://jsbin.com/kohifu/8/edit?html,js,output) Meteor's live data updating protocol

#### Misc

- [Angular-like data filtering on user input](http://jsfiddle.net/mindeavor/rpxwedje/)

- [Single component redraw](https://github.com/lhorie/mithril.js/pull/743)

- [Cursor Position](http://jsbin.com/mevuvi/1/edit?js,output) - uses config

- [Dropdowns (select boxes)](https://gist.github.com/pelonpelon/2fd055ec190cb49e37f4)

- [FLUX for Mithril](https://gist.github.com/MattMcFarland/25fb4f0241530d2f421a) - mini howto guide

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