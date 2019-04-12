## Express Sessions
To keep track if someone has already logged in or not, I used express sessions. So when a user has logged in I saved their ID and name. So when they like a profile I can use the ID and save it in the database.

## Compass
I used compass in order to have a visual representation of the database, instead of checking in the terminal. I was also familiar with phpmyadmin and so I wanted something similar which ended up being Compass.

With Compass you can not only connect to your local database but also with MongoDB Atlas.

## MongoDB Atlas
At first I used a local database but at the end of project Tech I've also connected succesfully with MongoDB Atlas. Which is practically the same als the local database but online.

## Heroku
To deploy my application I've tried ZEIT and Heroku, but in the end I sticked to Heroku because it was a bit easier to get it up and running. And it was the first to actually work. At first it didn't work because I didn't know how to connect Heroku and MongoDB Atlas, but I did know that because you can't commit a .env file on github there must be a way to connect it.

Later I asked Rowin how he did it and then I tried it once more with a little bit of help from him. And after struggling with the connecting because I had to whitelist all incomming request, and not only my IP adress. It finally worked! (after a couple of hours). So that's also the reason I also deployed 'Match Tag' which took les than an hour...