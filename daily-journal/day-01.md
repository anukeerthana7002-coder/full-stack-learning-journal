DAY 01 – INSTALLATION AND SETUP OF FULL STACK DEVELOPMENT TOOLS

1. OBJECTIVE

The objective of this activity is to download, install, and configure the essential tools required for Full Stack Web Development, including Node.js, MongoDB, Express.js, and Angular.

2. INSTALLATION OF NODE.JS

Introduction

Node.js is an open-source, cross-platform JavaScript runtime environment that allows developers to execute JavaScript outside a web browser. It is commonly used for server-side development.

Activities Performed

1. Visited the official Node.js website.
2. Downloaded the Node.js installer for Windows.
3. Executed the installer and followed the installation instructions.
4. Completed the installation process.
5. Opened Command Prompt.
6. Verified the installation using the following commands.

Commands Used

node -v
npm -v

Tools Used

- Node.js
- Node Package Manager (npm)
- Command Prompt
- Web Browser

Learning Outcomes

- Understood the purpose of Node.js.
- Learned how to install Node.js.
- Understood the role of npm in managing JavaScript packages.
- Learned to verify the installation using terminal commands.

Conclusion

Learned the installation process of Node.js and npm and understood their importance in Full Stack Development.

---

3. INSTALLATION OF MONGODB

Objective

To install MongoDB and configure the database environment required for Full Stack Application Development.

Introduction

MongoDB is an open-source NoSQL document-oriented database used to store and manage data in flexible JSON-like documents.

Activities Performed

1. Visited the official MongoDB website.
2. Downloaded MongoDB Community Server.
3. Installed MongoDB using the Windows MSI installer.
4. Configured MongoDB as a Windows service.
5. Installed MongoDB Compass.
6. Installed MongoDB Shell (mongosh).
7. Verified the installation and database connection.

Tools Used

- MongoDB Community Server
- MongoDB Compass
- MongoDB Shell
- Windows Command Prompt
- Web Browser

Learning Outcomes

- Understood the concept of NoSQL databases.
- Learned the MongoDB installation process.
- Understood the purpose of MongoDB Compass.
- Learned how to connect to a local MongoDB server.
- Gained basic knowledge of database configuration.

Conclusion

Learned how to install and configure MongoDB and understood its role in storing and managing application data.

---

4. INSTALLATION OF EXPRESS.JS

Objective

To install Express.js and understand its role in backend web application development.

Introduction

Express.js is a web application framework built on Node.js. It simplifies backend development by providing features to create web servers, handle HTTP requests, and develop APIs.

Activities Performed

1. Created a new project folder.
2. Initialized the project using "npm init -y".
3. Installed Express.js using "npm install express".
4. Verified the installation using "npm list express".
5. Created a simple Express application.
6. Executed the application using Node.js.
7. Tested the application through a web browser.

Commands Used

mkdir express-project
cd express-project
npm init -y
npm install express
npm list express

Program: app.js

const express = require('express');

const app = express();

app.get('/', (req, res) => {
    res.send('Hello! Express.js is working.');
});

app.listen(3000, () => {
    console.log('Server running at http://localhost:3000');
});

Execution

1. Created a JavaScript file named "app.js".
2. Added the Express application code.
3. Saved the file.
4. Executed the application using:

node app.js

5. Opened the browser and visited:

"http://localhost:3000"

6. Verified that the output message was displayed successfully.

Tools Used

- Node.js
- npm
- Express.js
- Visual Studio Code
- Command Prompt
- Web Browser

Learning Outcomes

- Understood the purpose of Express.js.
- Learned how to install packages using npm.
- Learned to create a basic Express server.
- Understood HTTP requests and responses.
- Gained practical knowledge of backend application development.

Conclusion

Learned how to install Express.js and create a basic web server using Node.js.

---

5. INSTALLATION OF ANGULAR CLI

Objective

To install Angular CLI and configure the environment for Angular application development.

Introduction

Angular is an open-source web application framework used to develop dynamic and interactive web applications. Angular CLI provides commands to create, develop, test, and manage Angular projects.

Activities Performed

1. Installed Angular CLI using npm.
2. Verified the installation using "ng version".
3. Created a new Angular project.
4. Started the Angular development server.
5. Opened and tested the application in a web browser.

Commands Used

Step 1: Check Node.js and npm versions

node -v
npm -v

Step 2: Install Angular CLI

npm install -g @angular/cli

Step 3: Verify Angular CLI installation

ng version

Step 4: Create a new Angular project

ng new my-angular-app

Step 5: Navigate into the project directory

cd my-angular-app

Step 6: Start the Angular development server

ng serve --open

Step 7: Open the application

"http://localhost:4200"

Verified that the Angular application was running successfully.

Tools Used

- Node.js
- npm
- Angular CLI
- Visual Studio Code
- Command Prompt
- Web Browser

Learning Outcomes

- Understood the purpose of Angular.
- Learned how to install Angular CLI.
- Learned how to create an Angular project.
- Learned how to run an Angular application locally.
- Understood the basic frontend development environment.

Conclusion

Learned how to install Angular CLI, create an Angular project, and run an application using the local development server.

---

6. OVERALL LEARNING OUTCOMES

Through this activity, I learned about four important technologies used in Full Stack Web Development.

1. Node.js: Provides an environment to execute JavaScript outside the browser.
2. MongoDB: Used to store and manage application data.
3. Express.js: Simplifies backend development and helps create web servers and APIs.
4. Angular: Used to develop dynamic and interactive frontend applications.
5. npm: Helps install and manage JavaScript packages.
6. Command Prompt: Used to execute development commands and manage projects.
7. Full Stack Development: Understood how different technologies work together to develop complete web applications.

---

7. OVERALL CONCLUSION

This activity helped me understand the initial setup process involved in Full Stack Web Development.

I learned about installing and configuring Node.js, MongoDB, Express.js, and Angular. I also understood how to use Command Prompt, execute npm commands, create project folders, initialize Node.js projects, install packages, create a basic Express server, and run an Angular application.

Overall, this activity provided a foundation for understanding the Full Stack Development environment and prepared me for further learning and practical implementation of web applications.

---

Activity: Installation and Setup of Full Stack Development Tools

Status: Update according to the installations you have actually completed.

Next Step: Learn the fundamentals of frontend and backend development and start building basic web applications.

Learn | Practice | Build | Improve
