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
    * heade
    * post
    * footer
* about
    * header
    * content
    * footer

####  [Build a static version with placeholder data #2](https://github.com/victorkane/blog-simple-next/issues/2)

The [zeit/nextgram](https://github.com/zeit/nextgram) example is a good example of a static placeholder site.

Let's

- [ ] Create pages
- [ ] Create required placeholder components
- [ ] Put in enough data to give our prototype basic functionality
    - [ ] Custom server to handle parametrized `/blog/:id`, even for this simple example
- [ ] Apply built-in next styled-jsx css (basic-css example)
