# Release 1

Based off of the [Requirements](https://github.com/EMSI-Tech/emsi-website/wiki/Requirements), the timeline can be split into a few different phases:
1. Set Up (_~1.5 month est._)
2. REST API (_~1.5 month est._)
3. EMSI Website (_~2 month est._)
4. Admin Portal (_~2 month est._)
5. UAT Testing (_~0.5 month est._)
6. Production Release (_~0.5 month est._)

Total: _~8 months est._

After the first release, we will need to plan for the next release and continue the cycle with smaller iterations.


## Set Up

In the Set Up phase, we need to figure out the architecture of the application and all third party libraries. From that, we then need to configure the droplets, jenkins pipeline, NodeJS/Express Server, React Apps, and Docker Containers. 

The NodeJS/Express Server needs to serve the react applications with the proper routing.

The development pipeline then needs to be set up with the proper credentials for the given environment so changes can be automatically deployed and tested. 

Once all the deveopment environments are properly configured and all libraries are connected in dev servers, then we can move to the next phase.

_~1.5 month est._


## REST API

The applications are data driven. This means we need to expose a REST API for the front end to consume that will provide the content to be displayed.

The work will be done primarily on the NodeJS/Express Server. The public api can be tested via POSTMAN. However, the authenticated endpoints will need to be tested on an example front end admin application due to the firebase authentication guidelines. 

Examples of endpoints needed include searching for churches, account management such as logging in, user profile management, locations management, location details management, and admin user management. 

We can move to the next phase once all the endpoints are tested.

_~1.5 month est._


## EMSI Website

The EMSI Website is the public facing experience. It contains multiple static pages, resusable components, global header and footer, and dynamic pages that makes service calls to render items on the page.

One of the main features is that each page and component supports both English and Chinese content togglable from the header. 

Because there are SEO requirements in upcoming releases, we will need to develop these pages with Server Side Rendering in mind.

Once each of the pages and dynamic parts are tested, we can then move to the next phase.

_~2 month est._


## Admin Portal

The Admin Portal contains the authenticated experience and content management part of the website. This should be in either a child route or subdomain of the production website. The admin portal will communicate with various tools created thus far including the REST API and Firebase api's and dashboard.

Users will be able to manage their own user data and the content of the location they are assigned to. There are varying levels of permissions starting from the master administrator. This master role can only be configured from the firebase dashboard.

While there are few pages in this portal, there will be many features to conduct e2e testing with. 

Once all features are e2e tested, then we can move to the next phase.

_~2 month est._


## UAT Testing

Ideally, we should be regularly pushing features to UAT and testing on our own. However, this phase will be communicating with the ministry team for User Acceptance Testing. 

During testing, there may be feedback that we will then need to take back and develop. 

Additionally, there are some tasks that should be finished at this time, prior to the release, such as the user manual and translation.

The estimate is given assuming there are little to no changes at this point. 

_~0.5 months est._


## Production Release

The Production Release should be almost an exact copy of the UAT version. However, there will be some configuration changes.

After deploying, the team will then need to test every single feature to the point, including setting up a test account.

Additionally, we need to check the analytics tracking for firebase and google maps services usage to determine if we need to upgrade the tier or refactor the current application. 

_~0.5 months est._

