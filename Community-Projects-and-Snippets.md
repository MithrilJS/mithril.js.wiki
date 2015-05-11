Here you will find a list of projects and code snippets created by Mithril users. Feel free to contribute.

- [Starter Kits](#starter-kits)
- [Templating](#templating)
- [Routing](#routing)
- [Animation](#animation)
- [Custom events](#custom-events)
- [Testing](#testing)
- [Isomorphism](#isomorphism)
- [I18N](#i18n)
- [Components](#components)
  - [Select](#select)
  - [Data Table](#table)
- [Storage](#storage)
- [Miscellaneous](#miscellaneous)
  - [Dependency Injection](#di)
  - [Bi-directional bindings](#bidi)
  - [Firebase integration](#firebase)
- [Community Projects](#community-projects)
- [Proofs of concept](#proofs-of-concept)
- [Pro Tips](#pro-tips)
- [Uncategorized](#uncategorized)

## Tools

### Starter Kits

- [mithril-rails](https://github.com/mrsweaters/mithril-rails) - a Rails gem that includes MSX

- [mithril boilerplate](https://github.com/velveteer/mithril-boilerplate) - A setup to get up and running with Mithril in an NodeJS environment. Includes LESS.

- [another mithril boilerplate](https://github.com/ng-vu/mithril-boilerplate) - Another setup to get up and running with Mithril in NodeJS. Includes MSX, LESS and Bootstrap.

- [mithril coffee starter](https://github.com/Whoaa512/mithril-coffee-gulp-seed) Basic setup for Mithril with CoffeeScript, Browserify, LESS, and Bootstrap out of the box.

- [mithril-hx](https://github.com/ciscoheat/mithril-hx) Mithril for the modern cross-platform language [Haxe](http://haxe.org).

- [mithril-quickstart](https://github.com/konsumer/mithril-quickstart) Quick start with NodeJs, Express, themable using bootswatch, authentication using JWT+bcrypt+mongodb and in-memory dev mongodb

### Templating

- [MSX](https://github.com/insin/msx) - React-based preprocessor that allows Mithril templates to be written with HTML syntax (e.g. `<div></div>` instead of `m("div")`)

- [msx-reader](https://github.com/sdemjanenko/msx-reader) - another MSX reader for JavaScript, powered by sweet.js

- [mithrilify](https://github.com/sectore/mithrilify) Browserify transform for converting Mithril view templates

- [mithril.sugarTags](https://github.com/jsguy/mithril.sugartags) Sugar'd tags for use with Mithril views, much nicer and succinct compared to normal view definitions with the same benefits

- [mithril-n](https://github.com/tomekwi/mithril-n) - pure DOM nodes in Mithril templates

### Routing

- [Mithril-Router](https://github.com/Nijikokun/mithril-router) - Django style router for Mithril.js

- [Mithril-ui-router](https://github.com/kawan16/mithril-ui-router) - a state-based routing system for Mithril in a similar way than ui-router for Angular.js

- [Moria](https://github.com/gitter-badger/moria) - a routing system for Mithril

- [Very simple router wrapper](https://gist.github.com/ArthurClemens/1b06a661c14bdb369f7c) to perform some action on route changes, for example call analytics

### Animation

- [mithril.animate](http://jsguy.github.io/mithril.animate/) A tiny library that allows you to declaratively bind CSS3 transition and transform animations to your Mithril elements via model properties. *UPDATE:* Now it's easier to add animations, and I've added keyframe animations: http://jsguy.github.io/mithril.animate/#Using_a_keyframe_binding

- [animator.js](https://gist.github.com/barneycarroll/c69fbe0786e37c941baf) A factory for decorating Mithril modules / views / elements with incoming and outgoing animations.

### Custom Events

- [Mithril-touch](https://gist.github.com/webcss/debc7b60451f2ad2af41) - handle touch and mouse events evenly with Mithril. Supports tap, dbltap, taphold (longpress), swipeleft, swiperight, swipeup, swipedown.

- [eventsMixin](https://gist.github.com/webcss/98fba43578c2954dd5cb#file-eventsmixin-js) - eventsMixin for Mithril for pain-free cross-component communication. Uses browser DOM events. Registered events are automatically removed on unload of component controller.

### Testing

- [mithril-query](https://github.com/StephanHoyer/mithril-query) A virtual Dom querying library to make traversal of templates easier for testing.

### Isomorphism

- [mithril-node-render](https://github.com/StephanHoyer/mithril-node-render) A node renderer that converts Mithril views to HTML on server side ([example usage](https://github.com/StephanHoyer/mithril-isomorphic-example))

- [misojs](https://github.com/jsguy/misojs): MIthril [iSOmorphic](https://groups.google.com/forum/#!topic/mithriljs/pxpj2MMIRYs) JavaScript framework

- [Another attempt](https://github.com/Satyam/mithril-isomorphic) at making Mithril work both [on the client and the server](https://gist.github.com/StephanHoyer/bddccd9e159828867d2a)

### I18N

- [Mithril-translate](https://github.com/kawan16/mithril-translate) - i18n for your Mithril applications

- [translate.js](https://github.com/StephanHoyer/translate.js) - i18n translations with support for placeholders and multiple plural forms

### Components

<a name="select"></a>
- [simple select component](https://github.com/lhorie/mithril.js/issues/81) - a simple component that wraps around `<select>`

<a name="table"></a>
- [sm-table](https://github.com/pinguxx/sm-table) -- semantic-ui data table widget with optional [pagination](https://github.com/pinguxx/sm-pagination)

- [mithril-elements](https://github.com/philtoms/mithril-starter-kit) by Phil Toms, a Starter kit for building apps with Mithril custom element types with [demo](http://philtoms.github.io/mithril-starter-kit), uses an older version of Mithril, includes Accordion, Jumbotron, Tabset/Tabs, Modal, Use of Occlusion Scroller

- [mithril-components](https://github.com/eddyystop/mithril-components) - a library of components, mixins and patterns.

- [mithril-bootstrap](https://github.com/ng-vu/mithril-bootstrap) - a lot of work has been done porting bootstrap to Mithril but the project is still in development.

- [Polythene](http://polythene.js.org/) - Polymer inspired modular implementation of Material Design

- [mithril-modal](https://github.com/HumanDesign/mithril-modal) from Human Design

### Storage

- [Mithril-storage](https://github.com/kawan16/mithril-storage) - A storage library for your Mithril applications (cookies, localStorage, sessionStorage, in-memory). 

### Miscellaneous

<a name="di"></a>
- [mithril-di](https://github.com/ilsenem/mithril-di) - a small utility tool to enable `dependency injection` ([usage example](https://github.com/ilsenem/mithril-todo))

<a name="bidi"></a>
- [mithril.bindings](https://github.com/jsguy/mithril.bindings) Succinct `bi-directional bindings` with pub/sub and the ability to create custom bindings.

- [PubSub mixin](https://gist.github.com/webcss/98fba43578c2954dd5cb#file-eventsmixin-js) - uses custom events

- [bidi.js by Barney Carroll](https://gist.github.com/barneycarroll/5b027897c6f07f131609) Component with `bi-directional bindings`. Can be used as extension to Mithril view language by patching m() [bidi example](http://jsfiddle.net/barney/g3zudyd3/) Uses the modulator extension.

<a name="firebase"></a>
- [m.firebase](https://gist.github.com/webcss/5d59d15fb07204c7d732#file-m-firebase-js) - use `firebase` in conjunction with Mithril.

- [Mithril.Elements](https://github.com/philtoms/mithril.elements) - composable custom element types for Mithril

- [Modulator](https://gist.github.com/barneycarroll/0e3c1b9811b47c012b13) - an alternative to `m.component` with a focus on precise controller identity, without mandating unique DOM elements per component

- [Superflux](https://github.com/dvcolgan/superflux), an opinionated model layer for Mithril based on Flux

## Community Projects

- [kyill-thrill](https://github.com/eiriksm/kyll-thrill) - a small single-request blog tool that uses Jekyll and Mithril

- [todomvc-mithril](https://github.com/jpmonette/todomvc-mithril) - an implementation of TodoMVC in Mithril

- [TodoMVC.com](https://github.com/tastejs/todomvc/tree/gh-pages/examples/mithril) - not always up-to-date with the current version of Mithril, but worth a look.

- [todomvc in livescript](https://github.com/farzher/mithril-livescript-todomvc) Possibly the smallest todomvc implementation

- [chessground](https://github.com/ornicar/chessground) A featureful, multipurpose chess board UI with mobile support. To be used standalone, or as a Mithril component.

- [lichess.org](https://github.com/ornicar/lila/tree/master/ui) The second most popular chess server. Uses 7 distinct mithril projects to handle playing, puzzles, analysis, tournaments, and more.

- [Myth player](https://github.com/altunyurt/myth-player) A simple html5 video player

- [SchoolHouseRock](http://collegequest.js.org/) demo game built with Mithril in a week-end game jam by [Josh Galvin](https://github.com/JoshGalvin), source code can be found [here](https://github.com/SchoolHouseRock/CollegeQuest)

- [Captain Vocab](http://ludumdare.com/compo/ludum-dare-32/?action=preview&uid=2293) MMO demo game, defeat monsters by learning Spanish vocabulary, that you can play [here](http://captainvocab.com/) and where you can see the source [here](https://github.com/denaje/captainvocab) 

## Proofs of concept

- [Helpers demo](http://jsbin.com/yabuwa/edit) for nesting components "functional style"

- [Multi-tenancy example](http://stackoverflow.com/questions/28613387/mithril-redraw-only-1-module/28631127#28631127) - running multiple independently rendered modules

- [Multi-tenancy with component support](https://gist.github.com/dhinesh03/4408820e78d14738f979)

- [A scroll-occluded](https://github.com/konsumer/mithril-occluded-media-list) bootstrap media-list example

- [carousel (sliding pages)](http://jsfiddle.net/barney/zc0kjk0L/) animator function called on every route change

- Examples of common header and footer, different content determined by route changes
 ([1](http://jsfiddle.net/barney/7j4xgeye/), [2](http://jsfiddle.net/7j4xgeye/72/))

- [Animated page flipping](http://jsfiddle.net/tinchoz49/up27xn2v/6/) using velocity.js

- [Video chooser/player](http://jsfiddle.net/up2nv7Lm/) font-awesome, bootstrap, velocity, fastclick

- [Tabs, jQuery integration](https://docs.google.com/spreadsheets/d/1UvihiFdKjKaEDE9NIWOwvYbb3XK9Ns3suRQCgTFzdRA/edit#gid=0) with some animation

- [Todo list with Bootstrap Modals](http://jsbin.com/fatupozopa/12/edit?html,css,js,output) 3 Modals with different updating content, use of radio.js, PubSub

- [Infinite Scroll](http://jsfiddle.net/7JNUy/1/) using innerHeight helper

- [Basic app with API call](http://plnkr.co/edit/e5dv97?p=preview) Well organized, well documented. Uses view-model and lodash

## Pro Tips

- [Naming, wrapping m.request, wrapping a layout, coding style for controllers to avoid 'this'](https://codereview.stackexchange.com/questions/68447/basic-singlepage-blog-application/68465#68465?newreg=bbe617310ffb4c11b7ecb832a8d6d625) Leo comments on StackExchange

## Uncategorized

- [Talk with Slides to fork](https://github.com/StephanHoyer/mithril-talk) to introduce mithril to you local meetup

- Proposals for event delegation/capturing ([1](https://groups.google.com/d/msg/mithriljs/EHBD2cHDiY8/ZfsiLdXBYwUJ), [2](https://gist.github.com/barneycarroll/16cdf52722f6addbdcd9), [3](https://www.npmjs.com/package/delegated))

- [SVG icon example](https://www.snip2code.com/Snippet/196199/SVG-Icons-with-mithril-js) - Read about [SVG in the documentation](http://lhorie.github.io/mithril/mithril.html#svg)

- [Finite State Machine (FSM)](https://gist.github.com/pelonpelon/aad56813a99946d64f38)