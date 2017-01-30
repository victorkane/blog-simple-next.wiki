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

- [ ] Create separate repo with process managed from this repo.
- [ ] Initially can return array of Json objects.
- [ ] Future enhancement: create db and full blown content server

##### Create content server

Create repo [blog-simple-next-content-server](https://github.com/victorkane/blog-simple-next-content-server)

Start server with `node server.js` or `npm start`.

Use your browser to grab posts at http://example.com/api/post, or:

```
npm install -g prettyjson
curl http://example.com/api/post | prettyjson
% Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                               Dload  Upload   Total   Spent    Left  Speed
100  1914  100  1914    0     0  28930      0 --:--:-- --:--:-- --:--:-- 29446
-
id:     f588d038-0cfd-4e4b-add7-959c332081bc
userid: ghqf0d90-306e-11e5-80b5-5b0f99bb025c
title:  Cheese Omelette
body:   Crack the eggs into a mixing bowl, season with a pinch of sea salt and black pepper, then beat well with a fork until fully combined. Place a small non-stick frying pan on a low heat to warm up. Grate the cheese onto a board and set aside. Add ½ tablespoon of oil to the hot pan, then carefully pour in the eggs.
new:    true
-
id:     f588d038-0cfd-4e4b-add7-959c332081bc
userid: jaaf0d90-306e-11e5-80b5-5b0f99bb025c
title:  Mushroom Omelette
body:   Omelettes are a breakfast classic. They are quick and easy to make. Mushrooms are a great omelette filling, and can be easily upgraded with other things, such as cheese or onion. If you don't like eggs for breakfast, you can always have your omelette for lunch or dinner.
new:    true
-
id:     f588d038-0cfd-4e4b-add7-959c332081bc
userid: 6eaf0d90-306e-11e5-80b5-5b0f99bb025c
title:  Baked Beans on Toast
body:   Preheat oven to 350 degrees F. In a Dutch oven, mix onion, pork and beans, mustard, maple syrup, light brown sugar, ketchup, and lemon juice. Top with the bacon pieces. Bake, covered, for 45 to 60 minutes.
new:    true
-
id:     5503b3f0-306e-11e5-8a3f-abf51e86c8d3
userid: 6eaf0d90-306e-11e5-80b5-5b0f99bb025c
title:  French Toast
body:   Beat egg, vanilla and cinnamon in shallow dish. Stir in milk. Dip bread in egg mixture, turning to coat both sides evenly. Cook bread slices on lightly greased nonstick griddle or skillet on medium heat until browned on both sides.
new:    false
-
id:     5ff02e60-306e-11e5-b55a-9f922d0a88e3
userid: 8db40830-306e-11e5-8d94-ef4b65a47e73
title:  Rocky Mountain Egg
body:   Rocky Mountain toast, A.K.A. bird's nest, cowboy eggs, egg-in-the-hole, eggs in a blanket, the Elephant Egg Bagel, frog in a hole, gas house eggs, moon eggs, and one-eyed monster.
new:    false
```

#### [Use data-fetch method to get data for each page and individual post #4](https://github.com/victorkane/blog-simple-next/issues/4)

- [ ] Make sure content server returns CORS headers
- [ ] Use data-fetch example method for `index` page
- [ ] Use data-fetch example method to get individual post by index from `api/post/:id
    - [ ] Add API to content server
    - [ ] Add call to `post` page

##### Cors headers from content server

```
var cors = require('cors');

var app = express()
app.use(cors());
```

##### [data-fetch example](https://github.com/zeit/next.js/tree/master/examples/data-fetch)

Code from example `index` page

```
static async getInitialProps () {
  // eslint-disable-next-line no-undef
  const res = await fetch('https://api.github.com/repos/zeit/next.js')
  const json = await res.json()
  return { stars: json.stargazers_count }
```

So we need to do the following:

* `npm install --save isomorphic-fetch`
* add the following code to `pages/index.js`

```
...
import Link from 'next/prefetch'   // instead of next/link
import 'isomorphic-fetch'
...
static async getInitialProps () {
  // eslint-disable-next-line no-undef
  const res = await fetch('http://reactpathways.org:5217/api/post')
  const json = await res.json()
  return { posts: json }
}
...
```

If you get "TypeError: Failed to fetch" it's because "the server isn't returning the CORs headers". See [FETCH IS THE NEW XHR](https://gauntface.com/blog/2015/02/11/fetch-is-the-new-xhr)

Now that we have support for using the data-fetch example method for `index` page to list posts, let's add support for getting individual post by id from `api/post/:id

We need to:

* Add GET api `/api/post/:id` to obtain a single post by `id` to content server

```
router.get('/post/:id', function (req, res) {
    var id = req.params.id
    var post = posts.find(function (post) {
        return post.id == id;
    })
    res.send(post);
});

```

* Add method to `post` page

If you have not already done so, make sure work is pushed to repo as branch `proto-data-fetch

```
git status
git checkout -b proto-data-fetch
git push -u origin proto-data-fetch
```

Then leave things ready for next prototype:

    git checkout master

And we're done!
