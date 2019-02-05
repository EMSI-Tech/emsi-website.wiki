# Overview

As described in [SEO](https://github.com/EMSI-Tech/emsi-website/wiki/SEO) wiki page, Server Side Rendering can help solve the SEO problem common for all Single Page Applications (SPA).

The set up was done using the details found in the following [article ](https://medium.freecodecamp.org/demystifying-reacts-server-side-render-de335d408fe4).

This page will also cover using **Redux to manage the state of the application** in the server and once it has been loaded to the client as well as how to use Redux to manage **required and deferred asynchronous calls** for the component being rendered. 

# Basic Steps 

1. Create basic React application with webpack (not CRA)
2. Create basic Express application that serves the dist folder and handles "/*" routes
3. Import the React application into the server file
4. Use renderToString method from react-dom/server module to that takes in the requsted route and component and returns the JSX HTML string for that route.
5. Set the html response headers and add the string into the index.html template
6. In the main bundle script that is loaded to the client, make sure to use hydrate instead of render.
7. Spin up the server and navigate to the localhost:{PORT}

When the browser receives the index.html file, the file should contain the React code for that route's view. Then, the React library is loaded and takes over the application from there on.

# Additional Requirements 

So following the steps above, the router set up from the article and React Helmet integration from the SEO wiki, we have a functional SSR React application that renders different routes and handles some basic SEO. 

## State Management

In more complex React applications, each component has its own state, and the resulting html that is rendered onto the page depends entirely on what that state is. 

### Example

Assume we have a page that shows a random number on the screen. The react component has a state called **num** and when the component loads, the component rolls a random number and sets the state to that number. 

Now assume that the server is rendering the component and rolls a number... say "3". The server then renders "3" onto the index.html file, which is sent to the client.

When the page loads, it will render the number "3" initially.

Now the page will load the React library and main bundle with some other fancy animations for this page. When this component is loaded on the client side, the component will reroll the number... say "7". Now the page will render the number "7" after a short delay.

### Why did this happen?

When we set the state to the number 3 in the server, we never told the client that we already determined the state of this component... Don't reroll the state again.

To do this, we could set a window variable called **window.numStateFromServer** by doing some magic on the serverside to keep track of that specific state, rendering it onto the index.html template, and then having this component read off of that window variable before deciding to reroll. It would work.

But as you can imagine, when you start adding more components and states, everything starts becoming a mess. Simply put, it's not a scalable solution. 

### Solution

Use Redux.

Redux is a React library that enforces a single state on the entire React application called a "store". Each component takes what properties and states it wants from that store through a mapping process. When an update to the store is needed, the component dispatches an event called an "action" that goes through another mapping process handled by a "reducer" and sets the new store. The process then begins anew and the component is rendered with the new state. 

To implement Redux into the SSR application, we can follow the instructions in the 3rd section "Redux" from [here](https://medium.freecodecamp.org/demystifying-reacts-server-side-render-de335d408fe4).

Basic Steps:

1. Initialize the Store when a page is requested
2. Render the application given the store to string
3. Retrieve the redux state by calling store.getState function
4. In the html template, add the rendered string and the code to set window.REDUXSTATE
5. In the client main bundle js, create the store from the window.REDUXSTATE
6. Add the store data to the redux provider 

By following these steps, the application state from the server is handed over to the client. And once the client loads the react library, because the state is the same, the client will produce the exact same HTML as the server rendered HTML.


## Required and Deferred Async States 

In enterprise level applications, often times there are some configuration variables that aren't baked into the source code. These variables are content managed from outside the application and application itself will make an async call to fetch the config data. Afterwards, we then use the config variables to render integral parts of the page such as the navigation. These variables are required, in a sense, to provide a better user experience. We don't want to see the page render with missing text and then suddenly popup. 

Often times, we have dynamic data that are rendered onto the page from an async call that may change frequently such as recommended articles on the bottom of the page. We don't need these articles to be rendered initially, and therefore they are deferred states. 

The implementation for required states can be found in the 4th section "Fetch Data" from [here](https://medium.freecodecamp.org/demystifying-reacts-server-side-render-de335d408fe4).

### Basic Steps

1. Define a list of required endpoints to call for each component as fetch promises
2. Retrieve that list of promises when page is requested
3. Map the list of promises into a Thunk store dispatch action
4. Wrap all of the jsx renderToString and populating index.html logic into a Promise all for that list
5. After the endpoints are called and the store is updated with the new application states, render the application on the server and send to the client

Notice that we are waiting until all required endpoints are called before rendering.

This means the more required states and endpoints we call, the longer the time it will take to render the final HTML on the server and send to the client. 

# Applying to the EMSI Website

Make sure we use React/Redux to handle the application state for each component. 

For all pages except the search results and continents pages, the state is the language and static html content. 

For the search results and continents pages, some parts are dynamic such as the church cards. These cards are rendered after making a call to the server for the church snippets data. They are not required and can be deferred to the client. 

**Update**
For day 1, we don't need to implement all of the Server Side Rendering features. The main requirement is that the page is SEO friendly to web crawlers.

There exists an npm library called [express-bot](https://www.npmjs.com/package/express-bot) to help determine if the request is coming from a human or bot. If human, then we serve the SPA. If bot, then we do SSR to generate the meta tags.
