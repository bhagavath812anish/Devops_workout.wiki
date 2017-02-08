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


output 
{"couchdb":"Welcome","uuid":"b9f278c743b5fc0b971c4e587d77582e","version":"1.6.1","vendor":{"name":"Ubuntu","version":"14.04"}}
You can now create a new database with the curl -X PUT command:

curl -X PUT localhost:5984/new_database
The results should look like this:

Output


{"ok":true}

Step 3 — Securing the CouchDB Installation

Changing the ownership controls what the CouchDB process can access, and changing the permissions controls who can access the CouchDB files and directories.

Before changing the ownership and permissions, stop CouchDB:

**sudo stop couchdb**


Change the ownership of the /usr/lib/couchdb, /usr/share/couchdb, and /etc/couchdb directories, and the /usr/bin/couchdb executable file, such that their owner is couchdb and they belong to the couchdb group.

sudo chown -R couchdb:couchdb /usr/lib/couchdb /usr/share/couchdb /etc/couchdb /usr/bin/couchdb

Now, change the permissions as executable 
sudo chmod -R 0770 /usr/lib/couchdb /usr/share/couchdb /etc/couchdb /usr/bin/couchdb
All that's left to do is restart CouchDB:

sudo start couchdb

CouchDB should now be up and running without any of its files or directories belonging to either the root user or the root group.


vi /etc/couchdb/local.ini

+bind_address =0.0.0.0

Step 4 — Accessing Futon

To connect securely to CouchDB, without making it publicly available, you can create an SSH tunnel from your local port 5984 to the remote server's port 5984.

You can use the following command, run from your local computer, to set up the tunnel:

ssh -L5984:127.0.0.1:5984 sammy@your_server_ip


Note: Remember to replace sammy with your username and your_server_ip with the IP address of your Droplet.

While the connection is open, you can access Futon from your favorite web browser, using port 5984. Visit this URL to display the helpful Futon page:

http://localhost:5984/_utils


Step 5 — Adding an Admin User
Now that we have CouchDB up and running, let's start using it.

Before an admin user is created, all users can access CouchDB with administrative privileges (although they require SSH access to the server first).

It's a good practice to create an admin account for CouchDB, to prevent accidental or unauthorized data loss.

To do this, click the Fix this link that appears in the bottom right corner of Futon. This will bring up a screen that allows you to create a CouchDB admin user, as follows:

Create a Database

If you didn't already create the database new_database, please do so now. This command should be executed from your local workstation:

 curl -X PUT http://localhost:5984/new_database -u "admin:password"
{"ok":true}


Create a Document

Let's begin by creating a new document.

curl -X POST -d '{"todo":"task 1", "done":false}' http://localhost:5984/new_database -H "Content-Type:application/json"


https://www.digitalocean.com/community/tutorials/how-to-install-couchdb-and-futon-on-ubuntu-14-04