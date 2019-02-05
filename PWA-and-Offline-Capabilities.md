# Overview

A Progressive Web App (PWA) is a website that leverages the progressive features of the browser to enrich the application and user experience. Features include installing the web app to device, push notifications, and offline capabilities. They are done using application manifest files, service workers, and various caching and storage strategies. 

A PWA commonly uses an app shell architecture as seen in a Single Page Application (SPA). In a SPA, the server handles all routing requests by serving the entire SPA to the client. The client then renders views depending on the route. 

In some cases applications are Server Side Rendered as seen in this [article](https://sunkanqiang.com/how-to-turn-ssr-react-spa-into-pwa/). Here, after the initial server side rendered page loads, the service worker installs a generic shell html file and caches it such that any subsequent routing will serve the generic shell.

# Applying to the EMSI website

In general, PWA is a Day 2 item. This means we need a working website first before adding enhanced features. 

## Installing on home screen

In order to leverage PWA features, the website needs to include a manifest.json that defines the application data such as entrypoint url, icons, and theme color. 

## Push Notifications

After installing to the device or desktop, the website is able to accept push notifications. This can be done through Firebase Cloud Messaging (FCM) for desktop and android devices. After registering an application, a server can use its library to push messages to the cloud. The cloud then pushes these messages to each device that allowed push notifications via browser prompt. 

For the website, we'd like to use push notifications for organization wide events and church events near the user. 

## Web Storage and Databases

Web Storage includes session storage and local storage. Databases include indexedDB (IDB). Session storage is good for temporary data that deletes after the user closes the browser. Local storage is good for data that persists. IDB is good for more structured data like jsons that are stored in large quantities. 

In our case, we would like to store the static pages into local storage since they rarely change. We would like to store church snippets into IDB. We'd like to store church details into session storage, but only the latest 2-3 churches since there are more properties in these objects than in the snippets.

## Service workers and caching

Service workers are registered in browser and intercept different events such as push notifications, but most importantly fetches (, or ajax calls). Commonly, ajax calls are cached into the browser so when it is called again, it will respond quicker. There are different caching strategies as seen [here](https://developers.google.com/web/fundamentals/instant-and-offline/offline-cookbook/).

For us, we will most likely cache the image resources such as icons and page background images. We won't cache JSON responses as the Cache API is not as widely supported as local storage.

## Offline capabilities

By caching the index html file shell, resources, and fetching page JSONs in the background, we can enable offline capabilities.

However, this feature is not as critical. We can save this for last.