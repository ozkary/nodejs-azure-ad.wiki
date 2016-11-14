Welcome to the nodejs-azure-ad wiki!

The application we are building is a Node.js backend API with an AngularJS front end. To follow along, create a web app on Azure and download the initial codebase by running the following command using the command window on an empty directory:
Clone the repo from Github. This creates a new folder (nodejs-azure-ad) and downloads the code.

git clone https://github.com/ozkary/nodejs-azure-ad.git


Update all the npm packages by typing (from the newly created folder nodejs-azure-ad)

npm init


This should update all the packages that are listed as dependencies in our package.json file. Now that we have the code, we can run it on its current state. From the command line and in our working directory, type the following:

node server


A NodeJs app should start showing the server location and some instructions on how to load the client user interface on the browser. Once the client application is loaded, the application looks like:

![ozkary.com azure ad app](ozkary.com azure ad app)
 

