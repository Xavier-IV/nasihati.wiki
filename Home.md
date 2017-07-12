# About Project

This project aims to promote the older project `Nasihati` to a more modularized and maintainable application. The project is forked from the original [Fakhrullah/Nasihati](https://github.com/fakhrullah/nasihati).

## Getting Started

To get started, you can start by clonning this repo:
```
$ git clone https://github.com/Xavier-IV/nasihati.git
```

This project require [NPM](https://www.npmjs.com/) to install its dependencies. Install NPM and run the following:

```
$ cd nasihati
$ npm install
```

We have create a script for you to add configuration file. Simply run this:
```
$ npm run configure
```

## Database

The application is provided with MongoDB json file.

Starting a MongoDB database. **Do not close it**
```
$ mongod
```

**In a new terminal**, run this command:
```
$ mongoimport --db nasihat --collection nasihats --type json --file nasihat.json
```

## Firing Up The Web

Simply execute:

```
node app.js
``

