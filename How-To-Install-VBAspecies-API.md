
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

At this point you have the 80% of the process done. The things that remain to finish are clone the github repository, import the species data to the MongoDB and install the Nodejs packages dependencies and that is it!.

So let's continue with the final steps!.

### Install Git

First of all you need to create an account on [GitHub](https://github.com/). If you already have one, just go to the next step.

For installing git on Ubuntu execute the next commands:

    $ sudo apt-get update
    $ sudo apt-get install git
That is it!. 

### Clone the GithHub VBAspecies API repository.

Now you can clone the git repository in a directory that you consider appropriate.

    $ git clone https://github.com/CodeforAustralia/VBAspecies
      Cloning into 'VBAspecies'...
      remote: Counting objects: 391, done.
      remote: Compressing objects: 100% (13/13), done.
      remote: Total 391 (delta 3), reused 0 (delta 0), pack-reused 378
      Receiving objects: 100% (391/391), 9.17 MiB | 125.00 KiB/s, done.
      Resolving deltas: 100% (197/197), done.
      Checking connectivity... done.

### Import The Species List

    $ cd VBAspecies/py
    $ python GetSpeciesList.py
    $ python ImportJsonMongo.py

### Install the Node.js Packages Dependencies

    npm install
    vbaspecieslist@1.0.1 /home/verofa/virtualenvs/VBAspecies
    ├─┬ body-parser@1.16.0 
    │ ├── bytes@2.4.0 
    │ ├── content-type@1.0.2 
    │ ├── debug@2.6.0 
    │ ├── depd@1.1.0 
    │ ├─┬ http-errors@1.5.1 
    │ │ ├── inherits@2.0.3 
    │ │ ├── setprototypeof@1.0.2 
    │ │ └── statuses@1.3.1 
    │ ├── iconv-lite@0.4.15 
    │ ├─┬ on-finished@2.3.0 
    │ │ └── ee-first@1.1.1 
    │ ├── qs@6.2.1 
    │ ├─┬ raw-body@2.2.0 
    │ │ └── unpipe@1.0.0 
    │ └─┬ type-is@1.6.14 
    │   └── media-typer@0.3.0 
    ├─┬ cors@2.8.1 
    │ └── vary@1.1.0 
    ├─┬ express@4.14.1 
    │ ├─┬ accepts@1.3.3 
    │ │ └── negotiator@0.6.1 
    │ ├── array-flatten@1.1.1 
    │ ├── content-disposition@0.5.2 
    │ ├── cookie@0.3.1 
    │ ├── cookie-signature@1.0.6 
    │ ├─┬ debug@2.2.0 
    │ │ └── ms@0.7.1 
    │ ├── encodeurl@1.0.1 
    │ ├── escape-html@1.0.3 
    │ ├── etag@1.7.0 
    │ ├─┬ finalhandler@0.5.1 
    │ │ └─┬ debug@2.2.0 
    │ │   └── ms@0.7.1 
    │ ├── fresh@0.3.0 
    │ ├── merge-descriptors@1.0.1 
    │ ├── methods@1.1.2 
    │ ├── parseurl@1.3.1 
    │ ├── path-to-regexp@0.1.7 
    │ ├─┬ proxy-addr@1.1.3 
    │ │ ├── forwarded@0.1.0 
    │ │ └── ipaddr.js@1.2.0 
    │ ├── qs@6.2.0 
    │ ├── range-parser@1.2.0 
    │ ├─┬ send@0.14.2 
    │ │ ├─┬ debug@2.2.0 
    │ │ │ └── ms@0.7.1 
    │ │ ├── destroy@1.0.4 
    │ │ └── mime@1.3.4 
    │ ├── serve-static@1.11.2 
    │ └── utils-merge@1.0.0 
    ├─┬ mongoose@4.8.1 
    │ ├─┬ async@2.1.4 
    │ │ └── lodash@4.17.4 
    │ ├── bson@1.0.4 
    │ ├── hooks-fixed@1.2.0 
    │ ├── kareem@1.2.0 
    │ ├─┬ mongodb@2.2.22 
    │ │ ├── es6-promise@3.2.1 
    │ │ ├─┬ mongodb-core@2.1.7 
    │ │ │ └─┬ require_optional@1.0.0 
    │ │ │   ├── resolve-from@2.0.0 
    │ │ │   └── semver@5.3.0 
    │ │ └─┬ readable-stream@2.1.5 
    │ │   ├── buffer-shims@1.0.0 
    │ │   ├── core-util-is@1.0.2 
    │ │   ├── isarray@1.0.0 
    │ │   ├── process-nextick-args@1.0.7 
    │ │   ├── string_decoder@0.10.31 
    │ │   └── util-deprecate@1.0.2 
    │ ├── mpath@0.2.1 
    │ ├── mpromise@0.5.5 
    │ ├─┬ mquery@2.2.1 
    │ │ ├── bluebird@2.10.2 
    │ │ ├─┬ debug@2.2.0 
    │ │ │ └── ms@0.7.1 
    │ │ └── sliced@0.0.5 
    │ ├── ms@0.7.2 
    │ ├── muri@1.2.0 
    │ ├── regexp-clone@0.0.1 
    │ └── sliced@1.0.1 
    ├─┬ morgan@1.8.0 
    │ ├── basic-auth@1.1.0 
    │ └── on-headers@1.0.1 
    └─┬ request@2.79.0 
      ├── aws-sign2@0.6.0 
      ├── aws4@1.5.0 
      ├── caseless@0.11.0 
      ├─┬ combined-stream@1.0.5 
      │ └── delayed-stream@1.0.0 
      ├── extend@3.0.0 
      ├── forever-agent@0.6.1 
      ├─┬ form-data@2.1.2 
      │ └── asynckit@0.4.0 
      ├─┬ har-validator@2.0.6 
      │ ├─┬ chalk@1.1.3 
      │ │ ├── ansi-styles@2.2.1 
      │ │ ├── escape-string-regexp@1.0.5 
      │ │ ├─┬ has-ansi@2.0.0 
      │ │ │ └── ansi-regex@2.1.1 
      │ │ ├── strip-ansi@3.0.1 
      │ │ └── supports-color@2.0.0 
      │ ├─┬ commander@2.9.0 
      │ │ └── graceful-readlink@1.0.1 
      │ ├─┬ is-my-json-valid@2.15.0 
      │ │ ├── generate-function@2.0.0 
      │ │ ├─┬ generate-object-property@1.2.0 
      │ │ │ └── is-property@1.0.2 
      │ │ ├── jsonpointer@4.0.1 
      │ │ └── xtend@4.0.1 
      │ └─┬ pinkie-promise@2.0.1 
      │   └── pinkie@2.0.4 
      ├─┬ hawk@3.1.3 
      │ ├── boom@2.10.1 
      │ ├── cryptiles@2.0.5 
      │ ├── hoek@2.16.3 
      │ └── sntp@1.0.9 
      ├─┬ http-signature@1.1.1 
      │ ├── assert-plus@0.2.0 
      │ ├─┬ jsprim@1.3.1 
      │ │ ├── extsprintf@1.0.2 
      │ │ ├── json-schema@0.2.3 
      │ │ └── verror@1.3.6 
      │ └─┬ sshpk@1.10.2 
      │   ├── asn1@0.2.3 
      │   ├── assert-plus@1.0.0 
      │   ├── bcrypt-pbkdf@1.0.1 
      │   ├─┬ dashdash@1.14.1 
      │   │ └── assert-plus@1.0.0 
      │   ├── ecc-jsbn@0.1.1 
      │   ├─┬ getpass@0.1.6 
      │   │ └── assert-plus@1.0.0 
      │   ├── jodid25519@1.0.2 
      │   ├── jsbn@0.1.0 
      │   └── tweetnacl@0.14.5 
      ├── is-typedarray@1.0.0 
      ├── isstream@0.1.2 
      ├── json-stringify-safe@5.0.1 
      ├─┬ mime-types@2.1.14 
      │ └── mime-db@1.26.0 
      ├── oauth-sign@0.8.2 
      ├── qs@6.3.0 
      ├── stringstream@0.0.5 
      ├─┬ tough-cookie@2.3.2 
      │ └── punycode@1.4.1 
      ├── tunnel-agent@0.4.3 
    	  └── uuid@3.0.1 

### Run VBAspecies API

Now it is everything ready for running the VBAspecies API:

    $ nohup nmp start & 
    Node server running on -> http://localhost:4443
    Connected to Database: mongodb://localhost/species

[Here](https://github.com/CodeforAustralia/VBAspecies) you can find information about How to use the VBAspecies API.

Enjoy it and everyone is wellcome to contribute because everyone can all do our part!
