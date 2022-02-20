**Have a problem?**

- Check out the [FAQ](./FAQ).
- Check out the [Getting Started](https://mithril.js.org/#getting-started) page.
- Check the pertinent section of [the API](https://mithril.js.org/api.html).
- Check out [Leo's excellent blog posts on Mithril](http://lhorie.github.io/mithril-blog).

Then come back here if you're still stuck.

***

## Table of Contents

- [Popular posts](#popular-posts-from-leos-blog) from [Leo's blog](http://lhorie.github.io/mithril-blog/)
- [Community Contributions](#community-contributions)
  - [Authentication](#authentication)
  - [Infinite Scroll](./Components#infinite-scroll)
  - [Drag-and-Drop](#drag-and-drop)
  - [Routing](#routing)
  - [Loading Indicators](#loading-indicators)
  - [Animation](#animation)
  - [Mashups](#mashups) - Mithril integration with other technologies
  - [Miscellaneous](#miscellaneous)
  - [Model Patterns](#model-patterns)
  - [SVG Charts and Mithril](#svg-charts-and-mithril)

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

## Community Contributions

### Authentication

- [User Authentication with tokens](https://gitter.im/lhorie/mithril.js?at=553b5129dcf9be9c3da2b498)
- [User Authentication with tokens 2](https://gitter.im/lhorie/mithril.js?at=55a39b2fadc533306a5d73f8)
- [Minimal Authentication](http://jsfiddle.net/iamjohnlong/7qcd4tak)
- [Authentication with conditional routing](https://gist.github.com/iamjohnlong/bf30a0bd32608fb7131f)
- [Authentication with conditional routing (Generalized, IE11+)](https://gist.github.com/isiahmeadows/2e1a78f24f1979f2b7eb)
- [Displaying different views based on permissions](https://gist.github.com/WreckedAvent/61a92d8fa2c12eda261161ed1f360ae6)

### Routing

- [Basic routing example](http://jsbin.com/gonuvo/edit?js,output) - switch routes from component
- [Wildcard routes](https://gitter.im/lhorie/mithril.js?at=553bdd1763c55be30636a16b)
- [Simple router wrapper](https://gist.github.com/ArthurClemens/1b06a661c14bdb369f7c)
- [Unique routes for page with/without overlay](http://jsbin.com/zutisu/4/edit?html,js,output)
- [Persist controller between route changes](http://jsbin.com/jehumo/4/edit)
- [Sort Routes Logically](https://gist.github.com/maranomynet/b3070a9aa08219566508) 
- [Common header and footer on route change 1](http://jsfiddle.net/barney/7j4xgeye/) (Mithril 0.x)
- [Common header and footer on route change 2](http://jsfiddle.net/7j4xgeye/72/) (Mithril 0.x)
- [Route dispatcher](http://jsbin.com/zenolu/edit?js,output) - deal with variable and unknown/unfound 404 routes
- Routing and Redux [gist](https://gist.github.com/ArthurClemens/327dda481b9fd227ee86) and [jsfiddle](https://jsfiddle.net/ArthurClemens/dzqv0s4q/)

### Model Patterns

- [A store-based model layer](https://gist.github.com/mindeavor/f7f88c1fe093159328a0)

### Drag-and-Drop

- [Integration with Dragula](http://codepen.io/henn1nk/pen/RWWrGo?editors=001)
- [Another Dragula sample](https://flems.io/#0=N4IgZglgNgpgziAXAbVAOwIYFsZJAOgAsAXLKEAGhAGMB7NYmBvEAXwvW10QICsEqdBk2J4A9ACoABABEAThgDmAVygYpcbAAdYUiWIA6aAOTK4MDcTkRqxYwG4jRoXGKyFi+bS0BZWgBMYKCkAXikACgBKUIA+KWAjKSSpFzcAfVgwNzDkROT840ZXAEZjCjz8pML4YgAmMorK6tcAZga0SuTm4gAWds6qouIAVn6B7oA2MaSAXUc0RtSpNOtFElCpXI7xoYB2aaahgA4DuadtpLkYYmU5DoSLysziRAjokLiMmCzyx-zVkivKKxZYA4i-AZSLC0ABuMCBQRgOAYFCkxAwckU11RcFot2oMBxEAARlAIGhFO84g9IfklhYwojkcR8BB-PNackltk0RisSy2RzOSl6K4NBtcfiYKz2Y1IUs4CSJSSyRSpAB+DQq8mKGVSV5oVRQIWc2BuNkADzSiuJGwADPM5QMIGAInBQmFjM9jNEacL8l8svg4DobDBwoGBWhAhaAPJgcIwSKo4qRE201hSILmeJOzkrCBrFkhskEiNg1nRmBxhNJlNpvOVVjnf0uiLZT3e32NyGW61KsI2jXLZ6VmPx8I26KvSP4WAU4iEdP+2clsPhPs21F21FJ5cDTPZix+-1JTcDrW2zUFotj6sTqf60GFkhzpiKRf7-MVtdl8-E7ddwbP4DxbYUXFoWA51oRRwi9b47FRSNgP9CCoKgGC4LBMpnyLFCDwhZJWHmYjnFFNx-A8LxfACIINnkJRqL8QIoCiR00CWBjPDkbwAEErgwd0wmBD5c0eJYyTFYSIEYLA4CpMTISuG47ikGSkTgfAsAwLRwg3WSFJPWllNuDosHCAADMkAGIABJgHUrBWAs1FHPwzpWHcqRSIWR4TNUoz8noagBMYIEYTQWjDJ7LlyJFBgMHJGA5CEzYYs6CLaPwfxaCwfBqEIaBKKYZA7RmQjTykTLAmy3L8sKqBirQZBihmdKpDOXz-UopRVAwcIhHRJKUsidr8nweg4Mo7wcJ67jvGYoItNhPdG3YMCMogGAAHcgWikDOn8sy4OyjwcK2SqknM0woGs71UUk4hwjmpjaKgN8siiSJkzG5JrtUazsIeiBXGeqieJolj8DBL6foOyoZi8-J1seHyfKMPLoWUBhntoahlGZfBiQCABPVEuOo-iYEE4DKBAcxYFsCBRTwO1EFqO02A4EBMBwPB8rgAQaHoRhmB4NhypAVUAGsEBQTg+Z4LAZMIaxyCoW5yB4EhiC0OBEDEMRsa0aXdToLAxGVxc1YAAVqfA7XwHpLZVtWtPJfB+Dp4gSa0bh6ZCiAtFEdgFf9ua+vdtBPaFzW8B1vWDbEah-DQfh8ow5R-DANQrny3KxAwXgMAtMQyWJOAxAjtQxBafBdnwWoq48SPlejr2qB9v28DgQPg65sO8GrjAo4F2O5C1kAE-1w2U7TzTqEz7Pc+lc3C+L0vy8r4fa-rxvm96tRR+oQXvd9-3XBJ2AJdYIA) correctly updating model after a drop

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

- [Mithril.js by Examples](https://mithril-by-examples.js.org/) - The missing addition to Mithril.js website with many up-to-date code examples that are often searched for and just work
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
- [Form validation example](http://codepen.io/dontwork/pen/dYdOgo) - with Parsley, use of Regex in validation
- [Content Editable example](http://jsbin.com/vihuyi/edit?js,output)
- [Login form](https://flems.io/#0=N4IgZglgNgpgziAXAbVAOwIYFsZJAOgCsEAaEAYwHs0AXGWvMAVzXJomoAIBleODtAAoAlJ2AAdNJ06wanGpQDW9SdNmcYAJ02VNqzvs0waTTVIlTpnCHAAylAOYOYAEwCSQ0RatWjJs5wAhIEKymj60gC+JBEyjpRMNCJisdKh9JwAvJwsLjCQaK6x0bHONACi2rrJ3j6cfqZSWjp6llExbXEOEEJMcFqYOCScAA4YcHAA7rouXqn1xo2cWPhGAI5M8Em1dTmaUIicAOQAFjQ0I3CIAPTX60Zw+D3XGCMQ11COPUcdu9I4NBOlBchyOAAUAPLcAAqP3m0hcGBoGEOwBy-TM2BgwzGE2mmhcnEi80iwnhnHwgPoggeI2o-SyAD4Up1dukpNlafSYJSlCpWXVmrosjk0HkCkUBVEyVKKeQkeQTjT4HS0AzMsydn8hZoRVy1TydeS0nyOaLxT1JX8iTKfMTLPb7ZJ1P0JgIRbw3dQRJJJMxWOwuJ9umgAGK6LAANQgMEmgjgyLoc0sDQCWEERzAEZ+LJ89KYACMsBAaIcYAA3ehyDW5uqu-jUfDBnrxxM8voDLHDBNInm4qYzYSUk7U5I1rVWHt0fAdzE4EVTvvjAcEkVHI4k22Cyu0fAjIw7mgAEXyGCYUCSW6i+minGQsXTR3wOpz9YE+DKlRaImEvysj6gDACxgKAcyOWdBhgRAc0fHoRkSZBIMyCCsQAXRzCdOHLDAoE2Q5FxnDFIL-PM0DgxIy0PJlOAIlD52yCsq0pDBNDKfBsNwmBimEX8HwzQDgNA4Yjn7fEQRgjNyJoRCsUyUSZlQ5AaAATxGGA5OXMT0OGTCOLwmi2z3TSZhIqxqCkyiq2ogj5NXBjD2Y1jjHYnDNj+bjeM6R8C0SBQ0CU1T1LgQtixobTjmbNAji3VCZSdNAViwBJaEEFxKHIJgcF3AtgWUnT9HLGM43LNBgRgZMfAgMBOEEQI30bGx7CcVwPB-WsfFTKRIvDTQoyKwQSrK-BFyvIlYk6u95iOABNBJOBYmAumcQkek4UrJjhAVvN86gMM4ahyCgCByEUfC+HfYMEjkW8jkuxJotiVCb0kUkQEiVCyCOtBFAQFB0CxPBQpOTRoBAMhTCgPAzguK5bhYEZFAcfAqCwa4gZBqAAAEAEZ8FxgA2NGS2B6AiFIEAVLUvBiDe1DIiAA)
- [Integrate Mithril in a static DOM](https://flems.io/#0=N4IgZglgNgpgziAXAbVAOwIYFsZJAOgAsAXLKEAGhAGMB7NYmBvAHgBMIA3AAmqgzhwAvAB0QAJwzEIaAOZjubKRgC0k6XNEgAzAqXFVnWo2FiAjNt0gAfCwD0HTtZFp2XXv0Fb1M+SEXKalK+WgBMeoFGJlpmoVa2DlzOro4eAqYSwXIRBkEasloALDmGxvBaAGzhNvaOyW48fOneWX4BuT6aYgCsJSpR5WLxtUmUIHAwsNTS9AiIOoiFAJwgAL4U6Ni48-gAVghUdAxMxHh2AFQuAPLiELIyGFBQAJ684jBSMGzcYLTi3ABZCDEQi3KDcAAM+FC3AARq8AALULBoOCkBgolwkYgABzgiDsdn2kDYbFg+DQMGIdmRqPR6LsGAAMgAvZ4siGhMB2FznHloFxHNHcODcITcLD4NHvbCC2bEbgAZQAKgBBABKYu4AHIAGQAYiWAHZLABubUuOV07jq1panhCazcYAubi8eXcTqyLVwAAUOIw4gmADEoLQpL7OPgpMQg-gvQBKBOu93WgCuE3EismMGmEHoPv9gZDYYjUZjccTybQbqFCoGovFfoDQZgofDxEj0eIsbg+AbSZTde4aZx+hgtvy9seaZgYqdLprbtTwspAHdJ74tZGZ3OANTcSNlP0J7gqbhmU-nT2tX1J7h2bgNu8pt1e33rzdyBOmlOrIcejKSiwrAX7euKnC7vOr6AlIhDxrQaZoGwO5QLO3DXmYELYRCp6PlhOEpim7zEGm4g1ouy5PhAMBrogT7ztwyAwW6WC+tq8atNqFAscuyBmBQ3ChIJ2iCYUgndAAuvgWAYDivofmmWCCRAp6OkxvFUWx2pwAGaCcfkKhooG3HOppVHLgA1jAzz0RAPFLhZTlpII9FoEp3AsOKAJwQhSEoRmMBZjmeb0He1bOZF3AAPw6vQFqOVFVH0dqtBgGA3HmU59B8BA1CWfRd6Mb6WXOc+z6ngel4OUlTmjuOYGKVgEW1W6CY1a13D0FgiETLQnBBYValOoFwVTDMaBNe1pVUd1vUwIhxD0Yew0jpm2bjfmk3voOiWRes3AzRK+CxhmnYqhqLWRVdFmSe1h17cu2lwLJTz9ruplARgIETreO1Jh1TnPa9UCmQABnCAhfF1NYACTABVqxPseYPTY9N2SX+Lj-gKaAXICiEMNwxC0MThBzgAIlcAIYfyw5sLQWAAKKwDgDCNootDUEpJz4AAjrO4jPBtuYk+IqpPCVICOAZvhiNWLiquIkjPPgYDiIzvoM8zrMnHACYyXJCmTCpq2UdwkzcLqurHT1SGdibZmJZwNF0StjFsWBgmTPg+hQ8QLWrNWQdjBMm2zHgZhGog3RrBsICYDgeD4NQghjEcjDMDsBbAHQYbiIg+qhEzADCJeFBCpo4-gaVgM6ed-PR+rpWAVeWmgsK0Gwrzm78DAqGA2DQLZ3CBhAjy-kuffEEZEAsjA9FmBUOIAB6TzjLiy3IRkGP85uxhgqLAltiCPOC+CFKKHwTCoi2T7WZFwI3OK0DIjDiPfigQLp-C2TIUAyBgCoECXNLKfwDKSXwiBQir0-owFeM84CEAwAzN2EIhKrwwSvbg+o2BfHwevduW9ZA70DIgQg-UgpOzdAfVEvxxBYEQHAagjwYC+jMPgbQP4UwqDXDAWEllgQqFoXAehjDmGsPYZw7haAN76UgmhOc5tZLiHuGgFQsAwBLQvDALAn81wQDYCCeioRdHr1DiFCacwQDdEQGYAAHGsSSVAAFoEsnMVACcth4CwMCUE0AET8BMKcKgZFyDzGxHiAkdgkI4ksrIFOjM7C+JBGCBEHCOEVGSX4sEewDggGIM8HE2xxjUFuDiU46xNhJ3mCk-xUAd4yiwGMMJeBIn4kJLE+JiSsDZNSdARpHwsDpPwBwiEdhpRDLyWMQpxS8DMPKZU5xXiakgABITBUJNuAAAllQAiZBbXW7M1hAA)
