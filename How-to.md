## Start Project
ionic start yourProject blank --type=angular
cd yourProject
npm install --save @ionic/storage
ionic g page public/login
ionic g page public/register
ionic g page members/dashboard
ionic g service services/authentication
ionic g service services/authGuard
ng generate module members/member-routing --flat

## credit
https://devdactic.com/ionic-4-login-angular/