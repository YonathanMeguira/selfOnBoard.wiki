* From the folder, in the command line, run ng-serve 
 Before you do so, make sure you have angular-cli version 1. 
 This will create a 'dist' folder. 
* You then go to terminal and go into the dist folder.
* Type : 'npm-start', this will init a server from this specific folder
* Go to your browser: localhost:4200 and you will see the app

### Manually deploying to JDEV/SOB

***

If you decide to manually deploy to JDEV01, you will have to change in index.html the `<base href="/">` to `<base href="">`