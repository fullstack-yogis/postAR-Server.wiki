* Clone repo
* cd into repo
* npm install
* Install heroku cli (make it global)
* > heroku login (use your heroku userid and password when prompted)
* > git remote add heroku https://git.heroku.com/postit-server.git
* Heroku expects master branch. So pull to master, and pull from master, and checkout master
* > git push heroku master 
* That should do it!

### heroku URL
https://postit-server.herokuapp.com

### heroku git repo
https://git.heroku.com/postit-server.git

### to access heroku server command line
heroku run bash -a postit-server