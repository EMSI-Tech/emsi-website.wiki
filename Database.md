# Overview

A database is used to persist data that can then be managed by other systems such as node servers through async api's. For us, we need to store organization, location, and user level data. Currently, we are using Firebase Realtime Database (RDB) because of its ease of use, low costs, and fast response times. 

There are plans in the future to migrate to Firestore, which is a more robust version the Firebase RDB and has just been moved into the general availability state. 

As opposed to traditional database management such as MySQL and MongoDB, Firebase databases are completely serverless and offer many ways such as REST APIs to manage the content. There are also additional features to using these kinds if databases on the Firebase platform such as storage management, user authentication and management, database rules (data protection and integrity), firebase cloud functions, and a single dashboard GUI to handle such tasks in one place.

# Database Groups

**Because the database layer is subject to change, I am writing this page from a very abstract level. Once we get started, we can make these abstract items more concrete.**

We have 3 basic groups of data to be put into our database:
1. Organization
2. Location
3. User

Organization data consists of the information required to render all of the EMSI website pages except for the location related pages. This includes (and not limited to) the homepage, organization, ministries, beliefs, seminaries, and courses pages. This also includes the configuration data to render the header and footer sections of the website. We are moving the static html content into the database to allow for SSR and multi language support. 

Location data consists of the location information required to render the church details and location pages. Each location will contain a set of properties described in more detail below such as details, services, events, news, staff, and ministries. Similar to organization data, location data will also need to support multiple languages.

User data consists the user information required to log in and content manage the church details. This data will partially be managed by Firebase Authentication and additional requirements from within this area in the database. For example, user creation, password, and roles will be handled via Firebase Authentication, while permissioning locations will be handled from within the database.

# Data Schemas

Data schemas describe the kinds of data constructs we will work with. The exact structures are subject to change.

## Profile Data

* Name
* Email
* Password (handled by firebase)
* Role (admin or master admin)
* Locations (Array containing id's of locations the user can manage)

## Location Snippet

* Location Details (item with Location Details Schema)
* Distance to location (if done through search)
* Sunday Service Times (array of items with Location Services Schema)

## Location

* Location Details
* Sunday Service Times (array of items with Location Services Schema)
* Ministries and Fellowships (array of items with Location Ministries Schema)
* Upcoming Events (array of items with Location Events schema)
* Pastoral Staff (array of items with Location Staff schema)
* News and Announcements (array of items with Location News schema)

## Location Details

* ID
* Name
* URL
* Address
* Phone Number
* Email
* Image Url
* Description
* Description (zh)

## Location Services

* ID
* Lang (en or zh)
* Name of service
* Time of service

## Location News

* ID
* Lang (en or zh)
* Text

## Location Events

* ID
* Lang (en or zh)
* Date
* Title
* Description

## Location Staff

* ID
* Lang (en or zh)
* Name
* Position
* Image Url

## Location Ministries

* ID
* Lang (en or zh)
* Ministry Language
* Ministry Name
* Ministry Times
