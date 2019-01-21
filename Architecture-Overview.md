## Overview

The EMSI website is technically composed of three different entities:
* Website
* Admin Portal
* Server

The website entity is the public facing part of EMSI website. Most of the users will end up landing on the home page of the website and navigate through to different areas such as the search page and seminary page. The website will be developed using React's CRA (create-react-app) and leverage the latest Bootstrap SCSS library.

The admin portal entity is the private part of the EMSI website. Users will need to be authenticated in order to access these pages. Only selected users will be allowed to use the admin portal. The admin portal is responsible for customizing and managing the web content in the public facing part of EMSI website. The admin portal will also use CRA as a scaffolding. 

The server entity is responsible for serving the website and admin portal entities, providing content through a REST API, and managing authenticated sessions for the admin portal. Additionally, under the hood, the server will handle SEO and SSR requirements to enable performant user experiences and search engine indexing. The server will be written using NodeJS / Express. SEO and SSR requirements will be done using react helmet and react loadable libaries.

Other entities that the EMSI website will use include:
* Google Maps Web API
* Firebase NodeJS SDK
* Firebase Admin NodeJS SDK
* Firebase Auth Web API
* Firebase Storage Web API

Google Maps Web API will be used by the server to retrieve the coordinates of a church and calculate the closest church to a given address or coordinates of the current location.

Firebase NodeJS SDK will be used by the server to manage the Firebase Realtime database, which in turn is the source of truth for the dynamic pages of the website entity and the web content managment features of the admin entity.

Firebase Admin NodeJS SDK will be used by the server the manage the Firebase Authentication features, which is the source of truth for master admin features of the admin entity.

Firebase Auth Web API will be used by the website to generate the authenticated session with firebase and used by the Firebase Admin NodeJS SDK for accessing heightened priveleges. 

Firebase Storage Web API will be used by the admin website to upload files to Firebase Storage. These content managed files will then be used by the church detail pages in the website.

**Below is a basic image of the entities and relationships with each other**

![EMSI Website Entities](http://drive.google.com/uc?export=view&id=1K1be8TXvPGRFtiQBOJUdDfDo-gJVVtSi)

## EMSI Website

See [EMSI Website](https://github.com/EMSI-Tech/emsi-website/wiki/EMSI-Website) for details...

## EMSI Admin Portal

See [Admin Portal](https://github.com/EMSI-Tech/emsi-website/wiki/EMSI-Admin-Portal) for details...

## EMSI Server

See [Server](https://github.com/EMSI-Tech/emsi-website/wiki/EMSI-Server) for details...

## REST API

The REST API will be integrated into the EMSI Server via Express and provide content for the website entity, content management and account management for the admin entity.

See [REST API](https://github.com/EMSI-Tech/emsi-website/wiki/REST-API) for details...

## Code Organization

aaaaaaaaaaaaaaaaaaaaaaaaaaa aaaaaaa aaaa

See [READ ME](https://github.com/EMSI-Tech/emsi-website) for details...

## Deployment Model

See [Deployment Model](https://github.com/EMSI-Tech/emsi-website/wiki/Deployment-Model) for details...

## Additional Topics

### SSR

See [Server Side Rendering](https://github.com/EMSI-Tech/emsi-website/wiki/Server-Side-Rendering) for details...

### SEO

See [SEO](https://github.com/EMSI-Tech/emsi-website/wiki/SEO) for details...

### Accessibility

See [Accessibility](https://github.com/EMSI-Tech/emsi-website/wiki/Accessibility) for details...

### PWA and Offline Capabilities

See [PWA and Offline Capabilities](https://github.com/EMSI-Tech/emsi-website/wiki/PWA-and-Offline-Capabilities) for details...

