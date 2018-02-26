= Paypal = 

I am trying to install PayPal-PHP-SDK.  I did it on my local machine which was a huge mistake.  Well I am not sure but I am having a helluva time trying to get it installed on the server.  I think I should just delete the whole folder and pull from github.  The problem is that when I updated the packages on the server I forgot to commit the composer.lock file.  After installing the paypal php sdk on my local machine the branches were different and now there is a conflict and I am having a very hard time.  What should I do?

First let me see what the repo looks like on github.  

Commits on Feb 25, 2018
Add composer.lock from laptop

root
root committed 17 minutes ago
e632226  
Merge branch 'master' of https://github.com/david-garcia-nete/policy-…  …

@david-garcia-nete
david-garcia-nete committed 38 minutes ago
4755047  
Update packages on production server

@david-garcia-nete
david-garcia-nete committed 2 hours ago
eb4b630  
Install paypal/rest-api-sdk-php

@david-garcia-nete
david-garcia-nete committed 2 hours ago
71b152d  
Commits on Feb 23, 2018
Add from header to email in usermanager

@david-garcia-nete
david-garcia-nete committed 2 days ago
d2a8c96  
Add from header to email in usermanager

@david-garcia-nete
david-garcia-nete committed 2 days ago


It looks pretty messed up.  I should create a branch all both servers just incase I bork master somehow.  Alright, now what should I do?  Well it just git push and then git install.  It looks like everything is ok.  The paypal php sdk is installed on the server though composer.  Now let me just see if I can get everything on my laptop back to normal.  Yep.  Everything looks good.  I did composer update and I want to say that all the packages are installed and up to date on both servers.  Also they are synced with git so I am going to continue with the tutorial.  Thank you God. :) 👍 

This is a reminder that I will need to think about development on my laptop without the ability to connect to paypal.  I will need to check the development environment.  Well I am not there yet.  I should not worry.  

