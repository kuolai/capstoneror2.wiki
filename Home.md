Welcome to the capstoneror2 wiki!
## Background
cs/cs5/ is my repository of development work. It started with asset-pipeline tag branch.

## Week2 Assignment Requirements
1 Herokuapp.com URL to demonstrate all functions
2 Github.com URL to show source code

### Logs To Achieve Requirement 1
$ heroku git:remote -a calm-journey-35972  #Picking a existing  calm-journey-35972.herokuapp.com
  
$ git remote -v 

                #heroku	https://git.heroku.com/calm-journey-35972.git (push)
  
                #origin	https://github.com/kuolai/capstoneror2.git (fetch)
  
$ heroku config --remote heroku
  
$ heroku run rake db:migrate --remote heroku
  

### Logs To Achieve Requirement 2

$ git remote add origin https://github.com/kuolai/capstoneror2.git #won't work

$ git remote set-url origin https://github.com/kuolai/capstoneror2.git

$ git push origin master #won't work

$ git pull origin master --allow-unrelated-histories #resolve conflict, in this case README.md

$ git push origin master