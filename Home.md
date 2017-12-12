# Short Name

Create a Map Server using Mongoose

# Short Description

Build a Node.js app that uses Mongoose for MongoDB and Express to make APIs

# Offering Type

Cloud

# Introduction

Mongoose provides an easy way to model your data with MongoDB. It connects to a MongoDB database and from there, you can configure your Node.js app to create, read, update or delete documents in the database. The express framework helps making an API quickly and easily for our Mongoose operations.

# Author

By Anthony Amanse

# Code

https://github.com/IBM/kubernetes-mongoose

# Video

# Overview

The pattern shows developers how they can easily configure their app to use a database for their application data. This Code Pattern is part of a bigger application. The map server will be used as a backend for a dashboard. The dashboard, using the data from the configured APIs of our server, will visualize that data and show a map to the users. The purpose of this app is so that anyone wanting to build a map for an event will be able to by just entering their data in MongoDB.

When the reader has completed this Code Pattern, they will understand how to:

* Implement Mongoose with NodeJS
* Serve the data with Express as APIs

# Flow

![Architecture](https://github.com/IBM/kubernetes-mongoose/raw/master/images/mongo-architecture.png)

1. A MongoDB is set up. Compose for MongoDB is used in this pattern.
2. User adds in mock data that matches the schema of the app.
3. User interacts with the deployed app via its APIs

# Included components

* [Compose for MongoDB](https://console.bluemix.net/catalog/services/compose-for-mongodb): MongoDB with its powerful indexing and querying, aggregation and wide driver support, has become the go-to JSON data store for many startups and enterprises.
* [Kubernetes Cluster](https://console.bluemix.net/containers-kubernetes/catalogCluster): Create and manage your own cloud infrastructure and use Kubernetes as your container orchestration engine.

# Featured technologies

* [Mongoose](http://mongoosejs.com/): A JavaScript framework that serves as a MongoDB object modeling tool.
* [Node.js](https://nodejs.org/): An open-source JavaScript run-time environment for executing server-side JavaScript code.
* [Databases](https://en.wikipedia.org/wiki/IBM_Information_Management_System#.22Full_Function.22_databases): Repository for storing and managing collections of data.


# Blog

Link to blog http://developer.ibm.com/code/?p=28657&preview=1&_ppp=d0ade19429

# Links

* **Node.js Code Patterns**: Enjoyed this Code Pattern? Check out our other [Node.js Code Patterns](https://developer.ibm.com/code/technologies/node-js/)
* **Mongoose**: [Mongoose](http://mongoosejs.com/) provides a straight-forward, schema-based solution to model your application data.