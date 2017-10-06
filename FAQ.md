Here is a quick FAQ page. Hopefully it can be added to over time.

## How do I get at the internal data so I can do things like exporting to a file?
* Add a `ref` to your react-table instance (<ReactTable ref={(r)=>this.reactTable=r} ... />)
* Create a mechanism outside your react-table instance that the user can click to perform the action
* Inside the handler for the action (e.g. an onClick handler for a button) use `this.reactTable.getResolvedState` to get the internal state of your react-table instance and use the `sortedData` element (which is an array of the displayed data).

## Does react-table support infinite scrolling?
No, react-table does not support infinite scrolling. This is part of a design decision to keep the code compact and performant.

