# Recipes and Snippets

> LINKS to short useful bits of code, often found in gists or pastebins.
 
## Background AJAX Loading Indicator

```javascript
var LoadingExample = {
  controller: function () {
    var ctrl = this
    // `background: true` is important here.
    // Otherwise Mithril will wait for the AJAX request to complete before rendering the view.
    ctrl.users = m.request({ url: 'users', method: 'GET', background: true })
  },
  view: function (ctrl) {
    return m('.users', [
      m('h3', "All Users"),
      usersView(ctrl), // Helper method to keep your view clean
      m('p', "etc. etc.")
    ])
  }
}

function usersView (ctrl) {
  // If ctrl.users() is empty, then the m.request has not completed yet.
  if (! ctrl.users()) {
    // This could be an animated ajax loader
    return m('p', "Loading...")
  }
  return ctrl.users().map(function(user) {
    return m('.user', user.name)
  })
}
```

## Dropdowns (select boxes)

```javascript
var DropDownExample = {
  controller: function () {
    var ctrl = this
    ctrl.data = m.prop([{ name: 'alice', id: 1}, { name: 'bob', id: 2 }])
    ctrl.selectedId = m.prop()
  },
  view: function (ctrl) {
    return m('select', { onchange: m.withAttr('value', ctrl.selectedId) }, [
      ctrl.data().map(function(person) {
        return m('option', { value: person.id }, person.name)
      })
    ])
  }
}
```