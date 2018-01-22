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
- [Internationalization](#internationalization)
- [Components](./Components)
- [Data](#data)
- [Storage](#storage)
- [User Interface](#user-interface)
- [Form](#form)
- [Miscellaneous](#miscellaneous)
  - [Alternate language integrations](#alternate-language-integrations)
  - [Dependency Injection](#dependency-injection)
  - [Bi-directional bindings](#bi-directional-bindings)
  - [Firebase integration](#firebase-integration)
  - [Composable Apps](https://github.com/kopa-app/mithril-app)
  - [Editor Extensions](#editor-extensions)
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
- [Mithril Exitable](https://github.com/barneycarroll/mithril.exitable.js) — a plugin for specifying Javascript exit animations to components when they are removed from view.
- [mithril-fx](https://github.com/ludbek/mithril-fx) A tiny package for UI animations.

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
- [mithril-express-middleware](https://github.com/tlaziuk/mithril-express-middleware) - middleware adding mithril.js route defs to express app written in TypeScript.

## Databases

- [Mithril Postrest](https://github.com/catarse/mithril.postgrest) - Help you authenticating in a PostgREST server

## Internationalization

- [Mithril-translate](https://github.com/kawan16/mithril-translate) - i18n for your Mithril applications
- [translate.js](https://github.com/StephanHoyer/translate.js) - i18n translations with support for placeholders and multiple plural forms
- [Example in production](https://github.com/flarum/core/blob/master/js/lib/Translator.js)

## Data

- [mithril-data](https://github.com/rhaldkhein/mithril-data) - A rich data model library for Mithril. It includes classes Model, Collection and State (View-Model). Also integrated with Lodash methods and it's extensible and customizable.

## Storage

- [Mithril-storage](https://github.com/kawan16/mithril-storage) - A storage library for your Mithril applications (cookies, localStorage, sessionStorage, in-memory). 


## User Interface

- [Mithril Pagination](https://github.com/PebbleRoad/mithril.paginate) - A Pagination component
- [Mithril Slider](https://github.com/ArthurClemens/mithril-slider) - Content slider for Mithril
- [Mithril Page Slider](https://github.com/ArthurClemens/mithril-page-slider) - Page slider for Mithril
- [SVG icon example](https://www.snip2code.com/Snippet/196199/SVG-Icons-with-mithril-js) - Read about [SVG in the documentation](http://lhorie.github.io/mithril/mithril.html#svg)
- [MMSVG - Mithril-ified SVG icons](https://github.com/ArthurClemens/mmsvg) - to `require` SVG icons in JS code

## Form
- [powerform](https://github.com/ludbek/powerform) - A powerful tiny form model.

## Miscellaneous

### Alternate language integrations

- [Thrillon](https://github.com/davidfestal/herd.thrillon) - Bindings for the [Eclipse Ceylon](https://ceylon-lang.org/) language, and integration with the [`ceylon.html`](https://modules.ceylon-lang.org/repo/1/ceylon/html/1.3.3/module-doc/api/index.html) module, to provide typesafe and reactive client-side HTML.

### Dependency Injection

- [mithril-di](https://github.com/ilsenem/mithril-di) - a small utility tool to enable `dependency injection` ([usage example](https://github.com/ilsenem/mithril-todo))

### Bi-directional Bindings

- [mithril.bindings](https://github.com/jsguy/mithril.bindings) - Succinct bi-directional bindings with pub/sub and the ability to create custom bindings.
- [bidi.js by Barney Carroll](https://gist.github.com/barneycarroll/5b027897c6f07f131609) - Component with bi-directional bindings. Can be used as extension to Mithril view language by patching m() [bidi example](http://jsfiddle.net/barney/g3zudyd3/) Uses the modulator extension.

### Firebase integration

- [m.firebase](https://gist.github.com/webcss/5d59d15fb07204c7d732#file-m-firebase-js) - use [Firebase](https://www.firebase.com) in conjunction with Mithril.

### Editor Extensions

- [mithril-emmet](https://github.com/FallenMax/mithril-emmet) - expand emmet (zen-coding) abbreviations to Mithril for VSCode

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
- [arkenstone](https://github.com/barneycarroll/arkenstone) - Powerful and flexible componentization for Mithril