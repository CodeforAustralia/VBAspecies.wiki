
VBAspecies API is building in a server side JavaScript platform with [Node.js](https://nodejs.org/en/) and [MongoDB](https://docs.mongodb.com/manual/introduction/) with a little touch of [Python](https://www.python.org/)* and [Panda](http://pandas.pydata.org/)*. These last two technologies were used for educational purposes only and are a small part of the API..

**Prerequisites**
----

- This how-to is based on an installation over an Ubuntu 14.04.4 LTS server that contains a stable version of Node.js in its default repositories.
- You should have a non-root user with sudo privileges.

###Install Node.js and npm (Node.js package manager)

As I mentioned before, Ubuntu 14.04.4 LTS contains a stable version of Node.js in its default repositories. Therefore, the only thing that you need to do is, first of all, refresh your local package index and then install it from the repositories:

    $ sudo apt-get update
    $ sudo apt-get install nodejs

The next step is check out if the installation went good typing for example the command to get the Node.js' version:

    $ node -v

Then you need to install the npm package, that will allow you to install modules and packages to use with Node.js.

    $ sudo apt-get install npm

And again you should check out the installation status getting the npm's version:

    $ npm -v

###Install MongoDB

In [this link](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/) you can find the whole and official procedure to install MongoDB on Ubuntu, as well as all the documentation related with the installation on other type of server.

Once the installation is complete, you can check the MongoDB version that has installed.

    $ mongod --version
    db version v3.2.11
    git version: 009580ad490190ba33d1c6253ebd8d91808923e4
    OpenSSL version: OpenSSL 1.0.1f 6 Jan 2014
    allocator: tcmalloc
    modules: none
    build environment:
        distmod: ubuntu1404
        distarch: x86_64
        target_arch: x86_64 

Another option to do that is using the MongoDB shell tool:

    $ mongo
    MongoDB shell version: 3.2.11
    connecting to: test
    > db.version()
    3.2.11

If at this point you get the next WARNING:

    MongoDB shell version: 3.2.11
    connecting to: test
    Server has startup warnings: 
    2016-10-17T04:59:33.862+0000 I CONTROL  [initandlisten] 
    2016-10-17T04:59:33.862+0000 I CONTROL  [initandlisten] ** WARNING:/sys/kernel/mm/transparent_hugepage/enabled is 'always'.
    2016-10-17T04:59:33.862+0000 I CONTROL  [initandlisten] ** We suggest setting it to 'never'
    2016-10-17T04:59:33.862+0000 I CONTROL  [initandlisten] 
    2016-10-17T04:59:33.862+0000 I CONTROL  [initandlisten] ** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
    2016-10-17T04:59:33.862+0000 I CONTROL  [initandlisten] ** We suggest setting it to 'never'
    2016-10-17T04:59:33.862+0000 I CONTROL  [initandlisten]

You must follow [this] (https://docs.mongodb.com/manual/tutorial/transparent-huge-pages/) post installation process and everything is going to be OK.

###Install Python

The first packages that you need to install are the depencencies:

    $ sudo apt-get install build-essential checkinstall
    $ sudo apt-get install libreadline-gplv2-dev libncursesw5-dev libssl-dev libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev

Then you have to download the Python package with the installer, for instance, in the Downloads directory:

    $ cd ~/Downloads/
    $ wget https://www.python.org/ftp/python/2.7.12/Python-2.7.12.tgz

And finally you can execute the next commands to install Python:

    $ ./configure
    $ make
    $ sudo checkinstall

### Install Panda and PyMongo
Follow the next instructions for installing Panda and PyMongo for working with MongoDB:

    $ sudo apt-get install python-pandas python-pip
    $ sudo python -m pip install pymongo

At this point you have the 80% of the process done. The things that remain to finish are clone the github repository, import the species data to the MongoDB and install the Nodejs packages dependencies and that it is!.

So let's continue with the final steps!.
