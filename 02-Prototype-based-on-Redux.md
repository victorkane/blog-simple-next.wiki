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
* App `<App><Provider>...</Provider></App>`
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
git push -u origin proto-redux
``` 

### Using Redux in our prototype

With the State shape already defined, our first attempt is to base ourselves on the lessons learnt in the Next.js `with-redux` example reviewed above, and lay out the following as a course to follow:

*  `./store.js` does NOT need actually contain dispatchable action(s), but will contain (probably a single) reducer, as well as handling store creation; we'll create a separate actions directory. 
*  The `./pages/index.js` and `./pages/post.js` become containers (the static `./pages/about.js` remains the same). They also wrap each mini-app ("page" as chunks are called in Next) with the Redux `<Provider>` component.
*  `./components/posts.js` and `./components/post.js` will split off the rendering presentational components.

One more point: In the [react-redux api doc](https://github.com/reactjs/react-redux/blob/master/docs/api.md#inject-dispatch-and-every-field-in-the-global-state) there is a strong admonition against injecting dispatch and every field in the global state with

     export default connect(state => state)(TodoApp)

> Don’t do this! It kills any performance optimizations because TodoApp will rerender after every action.
It’s better to have more granular connect() on several components in your view hierarchy that each only
listen to a relevant slice of the state.

However, since each `pages` chunk is actually already split up as a mini-spa, the warning is unnecessary. So we won't have a more granular connect()!

### Steps

* First, install redux, react-redux and redux-thunk middleware

```bash
npm install --save redux react-redux redux-thunk
```

* Create actions in their own folder
* Create initial version of `store.js`, but one for each mini-app. To the extent that each store includes a single reducer, there may be no need for `combineReducers`
    * `stores/home-store.js`
    * `stores/post-store.js`
* Change `pages` to chunk containers and app creators
* Create `./components/*` presentational components
* There is no fifth step :)
