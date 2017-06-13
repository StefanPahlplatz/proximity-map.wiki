## Table of Contents
1. [GUI explained](#gui-explained)
2. [The server](#the-server)
3. [Updates](#updates)
4. [The database structure](#the-database-structure)
5. [Notifications](#notifications)
6. [Tests](#tests)
7. [Deployment](#deployment)
8. [Firebase UI](#firebase-ui)
9. [Map icons](#map-icons)
10. [Grade](#grade)

## GUI explained
All numbers are references to the screenshots from [here](https://github.com/StefanPahlplatz/proximity-map/tree/master/Images/screenshots).

When you start the application you will be prompted with the registration/login screen (5), the registration process for the email sign-up can be found in the screenshots (6 and 7). Whichever registration method the user chooses, he will then be presented with the profile picture screen, where he can upload his own picture (8 and 10).
 
After the registration or login process is complete the user will be redirected to the main screen which shows a map and a toolbar at the bottom. The map shows the location of the user and the location of others (1). When the user clicks the picture of another user on the map, it will show the name of the user.

At the bottom of the screen, the user can find the options to go to the settings (12) or the user details (16).

## The server
For the server, I decided to use Google's Firebase platform. It seemed like best solution considering the time I had and the effort it would take setting it up.

## Updates
Updates to the clients are handled by Firebase. More information about how data is handled can be read [here](https://firebase.google.com/docs/database/android/read-and-write).

## The database structure
The database structure used in the Firebase database has the following structure:
```json
{
  "locations" : {
    "XFB0zcVGf6PiXBZuATZ3RtSNN1A3" : {
      "lat" : 40.712784,
      "lng" : -74.005941,
      "name" : "Name"
    }
  },
  "users" : {
    "uid" : {
      "dob" : "string",
      "gender" : "string",
      "name" : "string",
      "picture" : "string",
      "profession" : "string",
      "student" : true
    }
  }
}
```
The `locations` section in the database stores the longitude, latitude and name of every user, stored under said user's uid.

The `users` section in the database adds extra information to every user instance in the Firebase database, since the default Firebase user does not offer the ability to add extra fields.

The database is designed to have to make the least amount of joins as possible. I did not take the scaling of the database into account since this project will no longer be maintained after this semester.

## Notifications
Notifications are sent by the service that runs in the background. This service can be enabled and disabled in the settings (13). If the option to run the service and to send notifications are enabled, a notification will be sent when another user enters the proximity of the user (11), the trigger range can be determined by the user.

## Tests
For testing I used JUnit, because I wanted to write some simple tests and JUnit works perfectly for this. I tested the distance of the user to another user to test if the method worked correctly.

## Deployment
I deployed the app on Google Play. The app will be available on this account https://play.google.com/store/apps/developer?id=RBSP+productions

## Firebase UI
As mentioned in the section [GUI explained](#gui-explained), to handle the login and registration I used Google's Firebase UI - Auth. More information on this extension can be found [here](https://github.com/firebase/FirebaseUI-Android/blob/master/auth/README.md)

## Map icons
An extra feature I added to the application is the ability to see the picture of the users directly on the map (1 and 2).

## Grade
Even though the project in it's current state checks all requirements (and more), I feel like just grading based on the project, in this case, is not sufficient.

Considering the fact that I worked alone, finished all requirements in the first week and that I believe I have a deep understanding of the Android framework (relative to the average level of other students), I think that this should also be considered when deciding on the grade for this project. 

I believe that the purpose of the project and Android 2 as a course, is not the end result of the project, but learning how to make Android apps and in this, I have in my opinion, done very well.