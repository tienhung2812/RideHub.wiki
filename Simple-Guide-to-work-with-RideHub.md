## Working With Git 
### 1) Clone the Project 
```bash
$ git clone https://github.com/tienhung2812/RideHub.git
```

### 2) Try to run the code!
We found out that you may not be able to run ReactJS App.

```bash
<your path>/RideHub/front-end/ride-hub/$ npm start
> react-scripts start
sh: 1: react-scripts: not found
npm ERR! Linux 4.15.0-34-generic
.....
.....
.....
```
then try to issue the command
```bash
# Remove the node_modules folder
$ rm -rf node_modules
# Then try to resinstall node_modules again by
$ npm install

```
### 3) Update changes by pushing to GitHub
```bash
# This add entire files to push to GitHub
$ git add .
# Commit your changes 
$ git commit -m "Some Useful information here"
# Push to GitHub
$ git push origin master
```

### 4) To Get Updates
```bash
$ git pull 
```

### 4) Typical issues when working with git 
Sometimes you may find errors when trying to push your changes to github.

To push your changes, you may need to pull changes of others first, then push your own
```bash
# First Pull the changes
$ git pull
# Then trying to push again
$ git push
```
## Deploying RideHub web app to Heroku Platform
For RideHub, first , make sure you build the react js 
```bash
# Go to RideHub/front-end/ride-hub/
$ npm run build
# then you will see a new build folder
# we use that folder for deployment
```
Then copy the build folder in the same place with main.go

Suppose you already install heroku CLI tool, the final step is simple.
Otherwise, please see the below guide.
```bash
$ git push heroku origin
```


To install Heroku CLI, navigate to [The Heroku CLI | Heroku Dev Center](https://devcenter.heroku.com/articles/heroku-cli)
For Ubuntu 16+
```bash
$ sudo snap install --classic heroku
```

## Working with the Heroku Postgresql
To connect directly to the online version
```bash
$ heroku pg:psql -a ride-hub
```
To get the copy of the Heroku Postgresql
```bash
$ heroku pg:backups:capture
$ heroku pg:backups:download
$ sudo pg_restore --verbose --clean --no-acl --no-owner -h localhost -U postgres -d kazebus <the database>.dump
```


## 2) Backup the local version of postgresql database and restore via dumpfile
To create a dump of the given database in a custom format

```bash
$ pg_dump -Fc my_database > my_database.dump   
To restore from a dumpfile
$ pg_restore -c -d [database_name] [dumpfile_name].dump
Note: pg_restore you have created a database
$ createdb my_new_database
```
