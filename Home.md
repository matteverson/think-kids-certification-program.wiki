Welcome to the think-kids-certification-program wiki!

This project is based on a standard [AngularJS](https://code.angularjs.org/1.5.2/docs/guide) project from the [angular-fullstack-generator](https://github.com/angular-fullstack/generator-angular-fullstack).

The goal is to provide an administrator with flexible tools to create "assignments" and manage their completion by users. Assignments can contain as many fields as desired and include file attachments. Some users may be instructors or mentors with oversight of others, but any group can have multiple courses of assignments they need to complete.

There are two major sections to the project, the AngularJS client and a NodeJS server utilizing MongoDB as a data store.

## Client

The front end allows [Formly](https://github.com/formly-js/angular-formly)-compliant forms to be designed using an [online form designer](https://github.com/MacKentoch/easyFormGenerator). Users complete these forms as assignments. Assignments may be reviewed by instructors, and they are saved for later review. A complete user-to-user and user-to-group messaging system is included as well, with integrated email notifications of pending messages.

## Server

The server is a simple REST API alongside the static HTML+JS of the client. It currently runs on Heroku using MongoLab, but could be moved to any host supplying NodeJS and MongoDB.

## Building

Run `npm install && bower install` then `grunt build`. To start the local development webserver run `grunt serve`.

## Project Structure
    ├── client
    │   ├── app                 - All of our app specific components go in here
    │   ├── assets              - Custom assets: fonts, images, etc…
    │   ├── components          - Our reusable components, non-specific to to our app
    │
    ├── e2e                     - Our protractor end to end tests
    │
    └── server
        ├── api                 - Our apps server api
        ├── auth                - For handling authentication with different auth strategies
        ├── components          - Our reusable or app-wide components
        ├── config              - Where we do the bulk of our apps configuration
        │   └── local.env.js    - Keep our environment variables out of source control
        │   └── environment     - Configuration specific to the node environment
        └── views               - Server rendered views

An example client component in client/app

    main
    ├── main.js                 - Routes
    ├── main.controller.js      - Controller for our main route
    ├── main.controller.spec.js - Test
    ├── main.html               - View
    └── main.less               - Styles

An example server component in server/api

    thing
    ├── index.js                - Routes
    ├── thing.controller.js     - Controller for our `thing` endpoint
    ├── thing.model.js          - Database model
    ├── thing.socket.js         - Register socket events
    └── thing.spec.js           - Test