The purpose of this proposal is to specify the syntax of Mithril's upcoming support for rendering components within other components.

To start, you can think of `m.component({ controller: ..., view: ..., }, { x: 11 })` as creating a Mithril component, **preloaded** with the arguments `{ x: 11 }`.

Once you have a Mithril component, you can include it in a view like so:

```javascript
var MyComponent = m.component({ controller: ..., view: ..., }, { x: 11 })
m.mount(document.body, {
  view: function () {
    return m('.app', MyComponent)
  }
})
```

With regard to preloading, can **override** the preloaded arguments by providing the new arguments via invocation:

```javascript
var MyComponent = m.component({ controller: ..., view: ..., }, { x: 11 })
m.mount(document.body, {
  view: function () {
    return m('.app', MyComponent({ x: 22 }))
  }
})
```

## Example (with args)

Style 1:

```javascript
var MyWidget = m.component({
  controller: function (args) {
    console.log(args)
  },
  view: function (ctrl, args) {
    return m('div', args.test)
  }
})

m.mount(document.body, MyWidget({ test: 10 }))
```

Style 2:

```javascript
var MyWidget = {
  controller: function (args) {
    console.log(args)
  },
  view: function (ctrl, args) {
    return m('div', args.test)
  }
}

m.mount(document.body, m.component(MyWidget, { test: 10 }))
// Technically would work too
m.mount(document.body, m.component(MyWidget)({ test: 10 }))
```

## Example (without args)

Style 1:

```javascript
var MyWidget = m.component({
  controller: function (args) {
  },
  view: function (ctrl, args) {
    return m('div')
  }
})

m.mount(document.body, MyWidget)
// Technically would work too, equivalent to doing MyWidget(undefined)
m.mount(document.body, MyWidget())
```

Style 2:

```javascript
var MyWidget = {
  controller: function (args) {
    console.log(options)
  },
  view: function (ctrl, args) {
    return m('div', args.test)
  }
}

m.mount(document.body, m.component(MyWidget))
// Technically would work too
m.mount(document.body, m.component(MyWidget)())
```

## Override Behavior

```javascript
var MyWidget = {
  controller: function (args) {
  },
  view: function (ctrl, args) {
    return m('div', args.x)
  }
}

var preloaded = m.component(MyWidget, { x: 11 })
m.mount(document.body, preloaded) //=> <div>11</div>
m.mount(document.body, preloaded({ x: 22 })) //=> <div>22</div>

// NEEDS DISCUSSION
m.mount(document.body, preloaded()) //=> <div>11</div> or Error, since args = undefined?
```

## Detailed Example

```javascript
var Foo = m.component({
  controller: function(args) {
    console.log(args)
  },
  view: function(ctrl, args) {
    return m("div", args.test)
  }
})

new Foo.controller({test: 123}) // logs {test: 123}
m.mount(document.body, Foo) //<div></div>

var FooWithArgs = Foo({test: 555}) //does not log or render anything
new FooWithArgs.controller() //logs {test: 555}
m.mount(document.body, FooWithArgs) //logs {test: 555} and renders <div>555</div>

var FooWithoutArgs = Foo() //does not log or render anything
new FooWithoutArgs.controller({test: 234}) //logs {test: 234}
m.mount(document.body, FooWithoutArgs({test: 345})) //logs {test: 345} and renders <div>345</div>

//typical usage
m.mount(document.body, Foo({test: 789})) //logs {test: 789} and renders <div>789</div>
```

### Discussion is here [#530](https://github.com/lhorie/mithril.js/issues/530)