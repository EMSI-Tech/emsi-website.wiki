

**EMSI specific details can be found [here](https://github.com/EMSI-Tech/emsi-website/wiki/SEO#applying-to-the-emsi-website)**


## Problem 
In a traditional SPA, routing is done client side.

This means when the browser requests any routes within the domain, the server will serve the entire SPA to the client side.The client then takes the path and then renders the correct view.

With regards to code, the index.html file contains the meta data that will be used for the entire SPA and thus all routes. This is problematic if we want SEO to be customized depending on the content that is rendered after the SPA is loaded onto the page. 

### Example

Assume our application has two routes and views: Home Page and Organization Page

For the home page, we want the title (Home) and description (Welcome to the Home Page!) meta tags in the index.html. The page can be accessed via "/" route.

For the organization page, we want the title (Organization) and description (EMSI is an international church organization containing...) meta tags. The page can be accessed via "/organization".

When we navigate to "/organization" in our browser, the server serves the entire SPA with the index.html and meta tags for the Home Page. Now when we route to the organization page, the index.html doesn't actually change as it is just a shell for the SPA. 

Even if we change the meta tags after the SPA has loaded and we have navigated to the "/organization", the web crawlers won't wait for the javascript to change the meta tags. 

_Google bots may wait for the page to render before looking at the meta tags, but other ones may not such as social meta embedded links_

## Solution

In order to provide unique SEO requirements for each page, we need the server to handle routing and render the index.html page. 

For ReactJS, this can be accomplished using NodeJS/Express Server and ReactJS (/ Redux is optional) and React Helmet.

We can follow these [instructions](https://medium.freecodecamp.org/demystifying-reacts-server-side-render-de335d408fe4 ).

### Basic Steps

1. Create basic React application with webpack (not CRA)
2. Create basic Express application that serves the dist folder and handles "/*" routes
3. Import the React application <Layout/> into the server file
4. Use renderToString method from react-dom/server module to that takes in the requsted route and <Layout/> component and returns the JSX HTML string for that route.
5. Set the html response headers and add the string into the index.html template
6. In the main bundle script that is loaded to the client, make sure to use hydrate instead of render. 
7. Spin up the server and navigate to the localhost:{PORT}

When the browser receives the index.html file, the file should contain the React code for that route's view. 
Then, the React library is loaded and takes over the application from there on.

This may not seem like a big deal. However, this method allows us to now control what the meta tags should be on each page. 

### React Helmet

To populate the meta tags, we can use a React library called React Helmet. Documentation can be found [here](https://www.npmjs.com/package/react-helmet).

The usage within each component is fairly straight forward. 

To allow us to populate the index.html meta tags in the Express application, we will need to

1. Load the React Helmet library in the server js file.
2. Retrieve the meta tags data from the component by calling Helmet.renderStatic( );
3. Use the data to add the meta tag strings to the index.html template


## Applying to the EMSI website

For the EMSI website, we need SEO for every page, including each church's details page. 

For the Admin Portal, we only need SEO for the log in page. Because the SEO requirements is only one page, we don't need SSR and can rely on the React SPA index.html. 

For each page, we will need the chinese version as well, determined by the query parameter. 

It is important to note that the instructions above covers SEO requirements, but not SSR requirements. 

There are additional steps that ensure that the page state is properly loaded and the content that are asynchrous are rendered in the server before serving to the client. 

Details can be found [here](https://github.com/EMSI-Tech/emsi-website/wiki/Server-Side-Rendering).
