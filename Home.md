# Android development project for CSC 780 of SFSU

Week 11.22 - 12.5

1. Clear alarm button is working, which clear an alarm if there is one
2. Show dialog for user's confirmation if user want to clear alarm
3. Added arrows on street view to show on which side of the street the user is
4. If the user clicks the car icon where user sets alarm last time, user can see the street sweeping sign and 
5. have option to cancel alarm
6. SharedPreference that stores user's last parking location is working
7. Will added find car function
8. Will add overflow button
9. Will do the final code cleaning up

Week 11.15 - 11.21

Added toolbar
Added clear alarm option for the user to cancel the alarm on toolbar
Added a special marker to show where the alarm is set
The park marker will disappear if the clear marker btn has been clicked
Restructured the code for better reusability
Will mark on which street side street sweeping sign is

Week 11.8 - 11.14

The alarm time is accurate now
Notification is pushed when the time set for alarm is up
User can go directrly back to the app by clicking the alarm notification
Will added function that allow user to set when the desired alarm time
Will added function to show the parking where the alarm is not expired

Week 11.1 - 11.7

Successfully set alarm
Show an alarm marker on the place the user sets the alarm on the map
Will finish calculating the accurate alarm time
Will add action bar to do some settings

Week 10.25 - 10.31

Fixed the null pointer bug
Successfully connect the front end to the back end
The No Parking sign now shows the accurate street cleaning data
Will finish the alarm setting part
Will work on the new feature: push notifications

Week 10.18 - 10.24

Redesigned the street sweeping info window
Implemented the new info window, which looks close to the real street sweeping sign
Implemented the getStreetByAddress which queries the database according to the given address and return the refined and accuratestreet sweeping data
Will make the No Parking sign in the info window more close the real one
Will make setAlarm function working
Parking Sign in Info Window

Week 10.11 - 10.17

New layout: bigger map
Use marker and info window show location
Defined operations on screen
Start working on alarm
Will start working on drawing street lines
Will change info window layout as mock sweeping sign
Home Screen  Confirm Dialogue

Week 10.4 - 10.10

Add basic MVC and database classes
Will modify the layout in next week
Retrieved the useful data from the kml files offered by the SF city
Created a SQLite database, and loaded the data to the database
Created helper class connecting the application with the database

Week 9.27 - 10.3

Enabled the GPS to show current location
Enabled clicking map to show address in textview
Got street sweeping of San Francisco info kml files
Understood how kml works

Week 9.20 - 9.26

Created the project from scratch
Added Google Map
Added park button and clear button
Added textviews with hardcoded info
Old Home Screen
