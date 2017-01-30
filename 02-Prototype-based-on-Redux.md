### Review Next.js Redux example and document

* README
* ./store.js
    * reducer
    * startClock
    * initStore
        * isServer / !light /  createStore
        * ! isServer / light /  createStore
* ./pages/index.js (and ./pages/other.js) (app)
    * ./components/Page.js (container)
        * ./components/Clock.js (presentational)

To understand how the Page component uses connect, etc, review the [Redux Api Reference](http://redux.js.org/docs/api/) and especially the [react-redux API](https://github.com/reactjs/react-redux/blob/master/docs/api.md) and [Redux doc Usage with React](http://redux.js.org/docs/basics/UsageWithReact.html) and the section within that doc [Implementing Container Components](http://redux.js.org/docs/basics/UsageWithReact.html#implementing-container-components)

### Review

Make branch proto-redux to work on
