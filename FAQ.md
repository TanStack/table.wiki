Here is a quick FAQ page.

## What is the process for properly handling `onFetchData` so it can be triggered outside of ReactTable?

- you should set `manual` when using `onFetchData` because handling the other update callbacks (like `onSortedChange` will all cause a a double update if you pass their values back into ReactTable or cause confusion).  `onFetchData` gets ALL the details of the changes (like the `sorted`, `filtered` and pagination details) - store those in your state each time you do the backend call - you can use them again.
- `onFetchData` still has to update state (`setState`) with the results of the backend call (or it calls something else that updates some global state machine like `Redux` or `MobX`
- the state (usually called `data`) is passed as a `prop` to ReactTable - so when the `onFetchData` call has finished doing itself, ReactTable updates
- if you split out the backend call logic into a reusable function you can call it from anywhere else in the the component - like a `Refresh` button or a `Reload` button
- your function attached to your button (or whatever the action) can grab the `state` information (about sorting, filtering, pagination) and use that to call your reusable function - and can ALSO update the state (`setState`) that triggers off the update process again

This is just how React works - most React components don't allow you to change the state of children directly.

## ES2015
ReactTable uses ES2015+ standards and you should use a bundling tool to ensure that all code is correctly converted.  You may even have to consider including other javascript to bundle your application for a specific target platform.

## Can ReactTable handle "real-time" updates?
Sure! Obviously, because it is Javascript and based on the React lifecycle and dom-shadowing there are limitations.
However, here is a codesandbox.io example that simulates stock price changes for a 10 stock portfolio (you can switch it down to a 50ms refresh cycle - there may even be better performance gains if you use requestAnimationFrame outside to push new data in - this only uses setInterval):

https://codesandbox.io/s/wkxolyrpo5

## Can ReactTable autosize a column to the content?
No. ReactTable doesn't do this. It does provide column sizing out of the box and you can implement some type of persistence for this in your application.

## My ReactTable doesn't seem to display properly on Browser X - Help!
The most common instance of this is when the page control takes up the whole table space and no data is displayed.
This is not an issue with react-table but is browser compatibility mode related.
The suggested fix is to add `<!DOCTYPE html>` to force strict mode.

### IE11 Specific...
It seems as though IE11 can still end up not rendering the body of the table even with the doctype being correct. This is due to a quirk in relation to `flex`.
The root CSS of react-table (`.ReactTable .rt-table`) has a `flex: 1` statement. 
For IE11, this should be changed to `flex: auto 1` but, you
can override this CSS with your own anywhere after loading the default CSS file. 
This may be fixed in the future but has an easy workaround so will be low priority.

## Some samples on codesandbox.io are breaking
For some reason codesandbox.io breaks on some examples - complaining about the super expression being null.

This is not a react-table issue. It is something related to codesandbox. You need to go directly to the codesandbox page (not the embedded one) and clear your codesandbox cache (all of it) and then refresh the page.

## How do I control the sort/filter criteria from outside of my react-table instance and are there any special considerations I should make when designing my code?
Use the `sorted` prop to set your sort criteria.  Use the `filtered` prop to control filtering. There are some tricks to be aware of though:
* To be able to sort a column it has to be visible (hidden columns don't contribute to the sorting). If this is an issue for your use-case you may have to consider sorting your data outside in a data store (like Redux) first or possibly using `onFetchData` to get the data from the server (or any other reactive style of data facility).
* If you still want to use the sorting in react-table you can use tricks to size the column, disable the filter input, etc. to effectively disable and hide the column that way.
* If you intend to mix external sorting/filtering with user driven input from the table, you also need to consider handling `onFilteredChange` and `onSortedChange`. Your code will need to be intelligent around which input (the programmatic or user) takes precedence).
* You may also need to consider using a `debounce` routine as the filter input and sort changes are real-time (as the user types or clicks the changes happen). This is especially true if you plan on storing the sort or filter settings in a database. 

## How do I get at the internal data so I can do things like exporting to a file?
* Add a `ref` to your react-table instance (<ReactTable ref={(r)=>this.reactTable=r} ... />)
* Create a mechanism outside your react-table instance that the user can click to perform the action
* Inside the handler for the action (e.g. an onClick handler for a button) use `this.reactTable.getResolvedState()` to get the internal state of your react-table instance and use the `sortedData` element (which is an array of the displayed data).

## Does react-table support infinite scrolling?
No, react-table does not support infinite scrolling. This is part of a design decision to keep the code compact and performant.

## Headers sometimes get misaligned
Currently this happens because of an always-showing scrollbar (for instance, when a mouse is connected on a laptop, the scrollbars are always shown, at least on a Mac, that's the default). Currently, you can use this css to align them back:
```
.ReactTable .rt-thead {
  overflow-y: scroll;
}
```

## What is the 'best practice' regarding fancy rendering of a Cell?
For formatting output, it is recommended that you provide a `Cell` renderer for the column rather than using an `accessor`. `Cell` is any function you would like to write and takes a number of parameters including the original row (check the doco and examples for more detail - _Custom Cell, Header and Footer Rendering_). You can build any rendering you like from the row for that cell is part of.

The main reason for using `Cell` instead of `accessor` is that the content returned from `accessor` is what is used to perform sorting and filtering whereas `Cell` is just used for the visualisation of the data.

## What is the criteria for assessing issue priority?
There is a very small core team that is able to push out new versions as they work on other products also.

Therefore, as of late October 2017, the issues are being prioritised as follows:
* HIGH - this is a breaking issue with no workaround that impacts all users or all browsers
* MEDIUM - this is a non-breaking issue that has a moderately complex workaround
* LOW - this is a non-breaking issue with a simple workaround

All feature requests are automatically considered LOW as react-table is feature-complete based on the design goals of the author.
 