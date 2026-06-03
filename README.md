# MongoDB CRUD User Manager

A full-stack CRUD (Create, Read, Update, Delete) application built using Node.js, Express.js, MongoDB, Mongoose, and EJS with server-side rendering.

This project allows users to create, read, update, and delete user records while storing data inside MongoDB.

## Features

* Create new users
* Read all stored users
* Update existing user details
* Delete users from database
* MongoDB database integration using Mongoose
* Server-side rendering using EJS templates
* Static assets support using Express
* Clean folder structure following MVC principles

## Tech Stack

### Backend

* Node.js
* Express.js
* MongoDB
* Mongoose

### Frontend

* EJS
* HTML
* CSS
* JavaScript

## Project Structure

```text
mongo-crud-user-manager/
│
├── models/
│   └── user.js
│
├── public/
│   ├── images/
│   ├── javascripts/
│   └── stylesheets/
│
├── views/
│   ├── index.ejs
│   ├── read.ejs
│   └── edit.ejs
│
├── app.js
├── package.json
└── .gitignore
```

## Installation

Clone repository:

```bash
git clone https://github.com/YOUR_USERNAME/mongo-crud-user-manager.git
```

Move inside folder:

```bash
cd mongo-crud-user-manager
```

Install dependencies:

```bash
npm install
```

Run application:

```bash
npm start
```

Application runs on:

```text
http://localhost:3000
```

## MongoDB Setup

Ensure MongoDB server is running locally.

Example connection:

```js
mongoose.connect("mongodb://127.0.0.1:27017/mongo-crud-user-manager");
```

## Routes

### Home Page

```text
GET /
```

### Read Users

```text
GET /read
```

### Create User

```text
POST /create
```

### Edit User

```text
GET /edit/:userid
```

### Update User

```text
POST /update/:userid
```

### Delete User

```text
GET /delete/:id
```

## Future Improvements

* Authentication and authorization
* Password encryption
* User profile images upload
* Responsive UI improvements
* REST API support
* Search and pagination

## Author

Ritvik Verma