Step 1 — Preparing the Server
* Before we can install CouchDB, we need to ensure that the server is set up for it.
* Begin by updating the system:
          **sudo apt-get update**

* Install the software that allows you to manage the source repositories:

         **sudo apt-get install software-properties-common -y**

          -y flag tells that assume as yes responce prompt

Personal Package Archive (PPA) to your server. Secure key 
Add the PPA that will help us fetch the latest CouchDB version from the appropriate repository:

**sudo add-apt-repository ppa:couchdb/stable -y**

update package 

 **sudo apt-get update**



Step 2 — Installing CouchDB

install couchdb

sudo apt-get install couchdb -y


CouchDB runs on localhost and uses the port 5984.

curl localhost:5984

Note: If you don't have curl installed, you can use the sudo apt-get install curl command to install it.
