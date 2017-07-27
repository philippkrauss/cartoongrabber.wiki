The application cartoongrabber-web is integrated into [Heroku](https://www.heroku.com). You can see it live at https://cartoongrabber.herokuapp.com/cartoons. 

Access to the website can take some seconds, because free heroku version shuts down the app after 30 seconds of inactivity.

The following needed to be done to configure the integration into heroku:

1. Sign up at [Heroku](https://www.heroku.com)
1. create a new heroku app
1. link the heroku app to this github.
   1. as an alternative, the heroku git can be used as a remote
1. create the file 'Procfile' in the root of the repository. This file contains the call that heroku needs to perform to start the application. 
   1. Since this is a web application, the port needs to be properly mapped. The Procfile uses the variable $PORT, which is set by heroku.
1. The default gradle task did not match in this case, therefore it was necessary to set the variable `GRADLE_TASK=:cartoongrabber-web:build` inside the heroku app
1. Install the scheduler addon in heroku. To be able to do this, a credit card needs to be registered for validation purposes. 
   1. Heroku CLI is required for this. `heroku addons:create scheduler:standard -a <app name>`

After performing those steps, a click to the "Deploy branch" button in the heroku app will start the app.