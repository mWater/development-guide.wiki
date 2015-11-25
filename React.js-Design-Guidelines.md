* Use `class SomeClassComponent extends React.Component` not `React.createClass`
* Be sure to fully document with PropTypes:

```
# What class does exactly and what it's responsible for
class SomeClassComponent extends React.Component
  @propTypes:
    someprop: React.PropTypes.string  # Some comment

  handleSomeClick: =>   (use a fat arrow on all handle events)

  render: ->
```

* If initial state is needed, set like this:
```
  constructor: (props) ->
    super
   @state = { 
     somestate: somevalue   # Some comment about state
     ...
   }
```

* Use a fat arrow on all handle events. Prefix with `handle`
* Name all event props as onSomeEvent
* Don't store state as attributes (e.g. `@somevariable = something`). Use `setState`
* Be really explicit with where state is stored and keep it minimal
* Split complex components into simpler ones that each have no state. Most components should have no state whatsoever
* Document any logic in functions
* Use immutable objects whenever possible. That is, pass in an object as a prop and when it needs to be changed, pass out a fresh copy that has the changes, leaving the original untouched. e.g. lodash: `_.extend({}, origvalue, { somechange: 123 })`
* alias React.DOM as H e.g. `H = React.DOM` at the top of the file to simplify code
* usually alias React.createElement as R e.g. `R = React.createElement` at the top of the file to simplify code

Always use coffeescript-style `render`, **not** JSX:

```coffeescript
  render: ->
    H.div style: { paddingBottom: 20, position: "relative" }, className: "hover-display-parent",
      R SomeComponent,  # or React.createElement SomeComponent
        someprop: somevalue
        anotherprop: "anothervalue", # The comma here is important
          @props.children
```