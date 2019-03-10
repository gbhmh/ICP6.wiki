ICP6

We have created an node js express CRUD application using MongoDB

We have installed mongoDB in desktop and created a database for storing details of customer and used cmd to start server

![](https://raw.githubusercontent.com/gbhmh/ICP6/master/MongoDB.JPG)

![](https://raw.githubusercontent.com/gbhmh/ICP6/master/starting%20mongo.JPG)


In the application we have installed the following dependencies
dependencies": {
    "body-parser": "^1.18.3",
    "express": "^4.16.4",
    "express-handlebars": "^3.0.2",
    "mongoose": "^5.4.18",
    "nodemon": "^1.18.10"
  }

in db.js, we are connectiong to MongoDB using mongoose

![](https://raw.githubusercontent.com/gbhmh/ICP6/master/db%20js.JPG)

in employeemodel.js, we are defining schema for the database in MongoDb required for our application

![](https://raw.githubusercontent.com/gbhmh/ICP6/master/employeemodel%20js.JPG)

please find the pages for add/update and listing customers

![](https://raw.githubusercontent.com/gbhmh/ICP6/master/add%20hbs.JPG)

![](https://github.com/gbhmh/ICP6/blob/master/list%20hbs.JPG)


In employeecontroller.js, we have written the functions for adding, updating, deleting the customer and also validations for handling errors

Please find the sreenshots of our application running in the browser

![](https://raw.githubusercontent.com/gbhmh/ICP6/master/addnupdate%20customer.JPG)

![](https://raw.githubusercontent.com/gbhmh/ICP6/master/list%20customer.JPG)

Thank you