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
* Actions and Reducers
* Store (`createStore` enhanced with `applyMiddleware` to handle asynchronous data flow) 
* <App><Provider>...</Provider></App>
* Container components
* Presentational components

### Design state shape while implementing actions and reducers

#### Examples to follow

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
    * selectedSubredit: "frontend"

### Roll our own for the blog prototype

We take into account that there is a separate state for each ./page !

In the data-fetch example, the getInitialProps static function created something like the following:

* posts
    *  isFetching: false
    *  lastupdated: 1485799288675
    *  posts: Array[5]
        * 0
            * id
            * title
            * body
            * userid
            * new
        * 1
        * ...

### Make branch proto-redux

``` 
git checkout -b proto-redux
``` 

#### Actions and Reducers

With the State shape already defined we can create the actions and reducers.

#### Commit and Push new branch

```
commit -a "initial actions"
git push -u origin proto-redux
```

#### Create Store and link up with home page (app)




Useful since these examples are created with "create-react-app", a non-universal precursor to next.js:

[Using 'create-react-app with a Server, reading from a local database'](https://www.fullstackreact.com/articles/using-create-react-app-with-a-server/)
