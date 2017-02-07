
VBAspecies API is building in a server side JavaScript platform with Node.js and MongoDB.

**Prerequisites**
----

- This how-to is based on an installation over an Ubuntu 14.04.4 LTS server that contains a stable version of Node.js in its default repositories.
- You should have a non-root user with sudo privileges.

###Install Node.js and npm (Node.js package manager)

As I mentioned before, Ubuntu 14.04.4 LTS contains a stable version of Node.js in its default repositories. Therefore, the only thing that you need to do is, first of all, refresh your local package index and then install it from the repositories:

    sudo apt-get update
    sudo apt-get install nodejs

The next step is check out if the installation went good typing for example the command to get the Node.js' version:

    node -v

Then you need to install the npm package, that will allow you to install modules and packages to use with Node.js.

    sudo apt-get install npm

And again you should check out the installation status getting the npm's version:

    npm -v

###Install MongoDB

In [this link](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/) you can find the whole and official procedure to install MongoDB on Ubuntu, as well as all the documentation related with the installation on other type of server.