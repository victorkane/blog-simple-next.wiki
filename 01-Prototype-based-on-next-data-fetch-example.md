### Project page

[Project page](https://github.com/victorkane/blog-simple-next/projects/1)

### Issue documentation

#### [Thinking in React analysis and design for each page #1](https://github.com/victorkane/blog-simple-next/issues/1)

The [Thinking in React](https://facebook.github.io/react/docs/thinking-in-react.html) documentation page encourages the practice of breaking down the UI into a component hierarchy in order to discover the composable structure of an app. Five steps are enumerated, which we will roughly follow in the issues forming part of this project:

* Step 1: Break The UI Into A Component Hierarchy
* Step 2: Build A Static Version in React
* Step 3: Identify The Minimal (but complete) Representation Of UI State
* Step 4: Identify Where Your State Should Live
* Step 5: Add Inverse Data Flow

We have three pages, each built from composable, reusable child components:

* home
    * header
    * posts
    * footer
* post
    * header
    * post
    * footer
* about
    * header
    * content
    * footer

####  [Build a static version with placeholder data #2](https://github.com/victorkane/blog-simple-next/issues/2)

The [zeit/nextgram](https://github.com/zeit/nextgram) example is a good example of a static placeholder site.

##### Note on parameterized routing

Even though this is a simple example, we do need parameterized routing on the `post` page. We adopt a solution along the lines followed in the [next example for parameterized routing](https://github.com/zeit/next.js/tree/master/examples/parameterized-routing). See also the [custom-server](https://github.com/zeit/next.js/tree/master/examples/custom-server), etc., examples.

> What we are doing in server.js is matching any route with the pattern /blog/:id and then passing the id as a parameter to the pages/blog.js page.

The following steps must be observed:

* Install `path-match` as a dependency.
* Use a custom server, so from now on we have to start with `node server.js` instead of `next`. Change npm scripts accordingly.
* Add logic for route matching specifying query parameters.
* On the client side, add Link href/as pairs to create "clean urls" from url query; for example:

    <Link href={'/post/?id=' + clave} as={'/post/' + clave}><a>{post}</a></Link>

```
"scripts": {
  "_dev": "next -p 5117",
  "dev": "node server.js",
  "build": "next build",
  "_start": "NODE_ENV=production next start",
  "start": "NODE_ENV=production node server.js",
  "lint": "standard",
  "test": "echo \"Error: no test specified\" && exit 1"
},
```

Let's

- [ ] Create pages
- [ ] Create required placeholder components
- [ ] Put in enough data to give our prototype basic functionality
- [ ] Apply built-in next styled-jsx css (basic-css example) for individual posts

####  [Create simple version of content server with /api/post API #3](https://github.com/victorkane/blog-simple-next/issues/3)

Simple server running on another port:
