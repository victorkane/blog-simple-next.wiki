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

### Review [Redux async example](https://github.com/reactjs/redux/tree/master/examples/async) and document

> This example includes reading from an asynchronous API, fetching data in response to user input, showing loading indicators, caching the response, and invalidating the cache. It uses Redux Thunk middleware to encapsulate asynchronous side effects.

In order to have the create-react-app based example run on a port other than 3000, change the script in `package.json` from:

    "start": "react-scripts start"
to:

    "start": "PORT=5117 react-scripts start"

To review this, we need to see (following [sequence in Redux docs](redux.js.org/docs/advanced/)):


* State shape (see below)
* Actions
* Reducers
* Store creation
* <App><Provider>...</Provider></App>
* Container components
* Presentational components

### Design state

To copy an object ($r.state) in the console:

* Right click on the object and "Store as Global Object". ...
* in the console, type: JSON.stringify(temp1)
* At this point you will see the entire json object as string that you can copy/paste.

State from next redux example is very simple, no shape really:

{ lastUpdate: 1485802293134, light: true }

State from async redux example (sketch of state shape):

* state
    * postsByReddit
        * frontend
            *  didInvalidate: false
            *  isFetching: false
            *  items: Array[26]
            *  lastupdated: 1485799288675
        * reactjs
            *  didInvalidate: false
            *  isFetching: false
            *  items: Array[26]
            *  lastupdated: 1485799288675
    * selectedRedit: "frontend"


Make branch proto-redux to work on

Useful since these examples are created with "create-react-app", a non-universal precursor to next.js:

[Using 'create-react-app with a Server, reading from a local database'](https://www.fullstackreact.com/articles/using-create-react-app-with-a-server/)
