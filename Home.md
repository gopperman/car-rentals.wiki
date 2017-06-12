# Car Rentals

## Production
You can find the app hosted on [Github Pages](https://gopperman.github.io/car-rentals/).

**One import disclaimer:** In order for requests to the API to work, you must enable CORS in your browser. There are several handy tools that help with that. I like this [Chrome Extension](https://chrome.google.com/webstore/detail/allow-control-allow-origi/nlfbmbojpeacfghkpbjhddihlkkiljbi).

If you attempt to make a `no-cors` request to HotWire, they send an opaque response that isn't super useful. [Some other people have had this problem](https://github.com/danasilver/hotwire). 

## Tools and Frameworks

### JS

#### ES6
This app uses ES6 Javascript syntax. Once you know it, it produces cleaner code that is easier to read. Using `const` is a great way to force immutability in functions, which also helps with code legibility and helps prevent bugs and sloppy coding.

This app takes advantage of `fetch()` and promises to make asynchronous requests to the HotWire API

#### React
This app uses React.js for, well, everything. React's dead-simple state management, clean abstraction, and very performant reconciliation lifecycle for rendering components makes it preferable to Backbone or Angular.

For the most part, components are delegated only the information they need to render themselves. Each component has a single-purpose and concerns are separated as much as possible. Information is passed down one-way from parent components to their children. Presentation components are only allowed to mutate their own state, and only contain the state information necessary to do their jobs.

Redux could be used to great effect here, but might be overkill for an app this size.

#### Lodash
Lodash has a ton of convenient features for manipulating objects. `_.get` cuts the tedium out of defensively checking for keys in objects, `_.map` provides an es6-style iterator for objects, and `_.sort` is used to sort results, among other things.

#### For a complete list of modules used in this project, check out [package.json](https://github.com/gopperman/car-rentals/blob/master/package.json).

### CSS/Sass

Styles are located in `src/App.scss` and `src/styles`

I'm using Sass as a CSS preprocessor, and BEM as a class-naming convention. All the styles are loaded into a single SCSS file, rather than each component importing its own stylesheet.

## Debugging / Testing
This app doesn't have unit tests, yet. #SorryNotSorry

A variety of test can be found in `src/data` to test functionality and various error states without having to hit the API. Simply import the json into `App.js` and place it into the app state (rather than fetch).

Another way to test error states would be to block or modify outgoing requests using Charles or your browser's developer tools.

## Next Steps

There are obvious improvements that could happen in the future. I have logged a few of them as [issues](https://github.com/gopperman/car-rentals/issues). 
