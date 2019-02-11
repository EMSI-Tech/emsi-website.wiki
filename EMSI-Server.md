# Overview

The EMSI Server serves the admin portal and EMSI website. It also houses the REST API that will be used by both of the front end applications. To meet SEO requirements, it will also leverage Server Side Rendering technologies by using React Redux for uniform state management, react helmet for dynamically setting the meta data, and express bot for determining whether or not to use SSR or just serve the SPA.

The server will be created using NodeJS and Express. NodeJS is coded in JavaScript, which is the same language used by front end developers, and therefore easier to code in. It also scales and performs well. Express is a wrapper library for creating servers in NodeJS. We will be using Express to handle incoming requests to either serve the front end applications or pass into the REST API.

The REST API will connect to multiple Firebase SDK's such as Authentication, Realtime Database, Storage, and Admin to accomplish various actions described on the REST API page.

## Important Links

* [REST API](https://github.com/EMSI-Tech/emsi-website/wiki/REST-API)
* [Database](https://github.com/EMSI-Tech/emsi-website/wiki/Database)
* [SEO](https://github.com/EMSI-Tech/emsi-website/wiki/SEO)
* [Server Side Rendering](https://github.com/EMSI-Tech/emsi-website/wiki/Server-Side-Rendering)
* [Deployment Model](https://github.com/EMSI-Tech/emsi-website/wiki/Deployment-Model)
