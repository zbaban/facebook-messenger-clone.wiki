# Welcome to the facebook-messenger-clone wiki!

## Project highlights
This is a simple Facebook Messenger replica. The user will be asked to enter his name ( if not will see shown as Unknown User ) and will be able to chat with different users in the room.  

 ## Live Demo
https://facebook-messenger-clone-67aef.web.app/

![Facebook Messenger Clone](https://github.com/zbaban/facebook-messenger-clone/blob/master/Snip.png)

## How to run the project

To run the project, update the following:
1. Update firebase.js file your created firebase project settings. (Create a collection by the name messages, a document named message(username, message)

2. Download material-ui icons (https://material-ui.com)
$npm install @material-ui/core
$npm i @material-ui/icons

3. Install firebase tools to import in the project
$sudo npm install -g firebase-tools
$sudo firebase login
$sudo firebase init
https://firebase.google.com/docs/cli

4. build the project deploying to publish your updated firebase data to the project
$npm run build
$firebase deploy


For questions please email me : zaidbaban@gmail.com


