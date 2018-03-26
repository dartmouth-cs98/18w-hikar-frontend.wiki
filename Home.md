# Hikar
### Team Members | CS98 18W

![Image of HikAR](https://github.com/dartmouth-cs98/18w-hikar-frontend/blob/master/team.JPG)

## Problem Statement

Hiking on unfamiliar trails can often lead to major issues if you veer off of them, even for just a short amount of time. Sometimes, the trails can be less prominent in certain areas and the directional signs could be confusing, especially at dawn/dusk. Our target users would be hikers that want a better way to follow a trail, and return to it if they are ever led astray.

## Impact

This project can potentially affect all who enjoy hiking the outdoors but worry about getting lost. This could also have social aspect in which previous hikers could leave tips and information for those who wish to know more about the trail.

## Prior Work

* ARCity - This application allows users to navigate using both a map and AR, and lists relevant information about places along the way. Our app will provide similar functionality though it is tailored to natural trails and requires the ability to be used offline.

* Waze - This application allows the user to view user-generated paths and shortcuts in addition to user-generated warnings. Our app will incorporate user-generated paths along with the trails that we pull through the Google Maps API. 

* Google Maps Offline - This application allows routes and maps to be downloaded and used outside of wireless connectivity. The navigation uses GPS rather than antennae. Our application will rely on this functionality heavily as we plan to have the trails be displayed even when connection is not available.

* Fitness AR - This application uses ARKit and Unity Mapbox SDK to allow users to recreate a run or hike and share it with friends. The app tracks where the user goes and then allows for the trail to be visualized in AR. Our app differentiates from this app because the trails themselves are viewed real-time through AR, instead of being recorded to be viewed later.

* Augmented Outdoors - This application uses AR to identify feature points (most likely using Google Places API). As stretch goals, our app will have this functionality as well the ability to view user-generated feature points.

* Maps 3D Pro - This application allows for users to visualize their planned hike in 3D, and shows relevant topological information. Our app will use similar data, though instead of presenting the information as a 3D model, it will be an AR overlay.

* Spyglass - This application utilizes an AR overlay that shows GPS location, position relative to waypoints, and a compass. It allows the users to set points of interest and navigate back to them using the compass. Our app could implement something similar as a subfunction, though the main component of our app focuses on displaying the main trail itself via AR.

* ViewRanger - This application uses GPS navigation and Ordnance Survey maps to assist the user on a hike in a similar way to the Maps application. Our application will use something similar, possibly the same Ordnance Survey maps, to guide the user using AR instead of a map view.

* MapMyHike GPS Tracking - This application allows users to track their hike using GPS and then provide a report on distance, time, and location. The hike is displayed on a map view that can be viewed by the user at anytime. Our application may incorporate similar functionality when submitting user-generated paths, though we would have to convert the 2D map view into an AR overlay.

* Hackathing1-JoshThomas - This application uses AR to view where feature points are within a 1km range as well as see any associated data. Our app will use this functionality but with a smaller range.

## Proposed Solution

With the understanding that MSP coverage rarely extends to most hiking locations, our solution to this potential pathfinding problem is to create an offline trail guide that provides the user with exact, visible routes to take and ensure that he/she will never get lost. This application also caters to hikers who enjoy sharing personal experiences on trails, and elevates this experience sharing to allow other hikers to view the exact points of interest through an AR framework. Users will download the offline map, then have access to a handheld guide that will indicate the exact routes to take as well as comments and points of interest sourced by the hiking community.

## Team

Raunak Bhojwani - Has worked previously on both iOS and Android apps that will be useful to this project. Has also played around with Unity and ARKit for his HackAThing so he has just started exploring those. Some databases experience, and absolutely no artistic ability. Is outspoken, and really enjoys working in a team environment. Happy to work independently and in pair programming.

Dami Apoeso - Technical: React, Javascript, Databases, Worked with iOS swift like… once, UI design. Work Style: either alone or in groups. 

Gregory Hunter - C, C++, C#, Python, MATLAB, Java, JavaScript, GNU/BASH, HTML. Enjoys working in groups and alone.

James Wang - Java, C, Unity/C#, C++, Python, R, JavaScript, HTML, CSS, SQL, MongoDB, GNU/BASH. Enjoys working in groups and alone.

Johnny Brady - java, javascript, python. Very familiar with android and web dev. Comfortable doing backend (Mongo, mySQL). Has used google apis. No experience with iOS. Comfortable working both alone and in groups. 

Josh Thomas - Skills: Objective-C, a little Swift, AR with Vuforia but not ARKit, some Google Maps API, UI design, computer vision. Work style: Binge coding.

## Strategy 

Minimum viable product features:
  * Users (creation and login)
  * Storage of trail maps
  * Offline usage of trail maps
  * AR overlay/navigation on top of users’ selected trail
  * Consistent user location tracking with correct AR navigation

Optional Stretch goals:
  * User-created trails and notes
  * Compass functionality
  * Feature points generated with Google Places

Testing (in descending order of importance): 
1. Test that user-creation works and users can login
1. Make sure user-selected maps/trails can be downloaded and saved to phone’s internal storage (and then, can be deleted after trip is complete if user so pleases). 
1. Test offline user location tracking on top of downloaded trail map 
1. AR overlay/navigation works as user moves along the trail

Ultimately, when we get these features working, the main application testing will consist of us actually using our app on a few local trails. 


## Implementation Challenges

### Trail API
While there is no shortage of API’s that provide trail data, in order to navigate our user, we will need an API that provides longitude, latitude, and altitude information for the entire trail or enough of it that we can properly construct a AR path.

### Map storage/data flow:
(Getting the data, storing it, then pushing it to the user)
Getting the navigational data to the user could present problems and will probably be a balancing act between our ability to store the data, the user’s local storage, and the response time of the API we use.


### Battery life
Running AR on top of navigation could cause excessive battery drain. We will have to look into methods to manage battery life so that it is practical for the user to depend on our app for guidance throughout the hike. 

### AR in geolocation that also has elevation
We suspect that making the AR overlay could present the largest problem. This is because we don’t think that the trail API will provide consistent/accurate enough altitude data to produce a AR “path” that appears to lay on top of the trail. We are hopeful that we can develop a method that will allow us to do this effectively. 

## Meeting Schedule
Our meeting schedule includes 3a class times as well as flexible meeting schedules according to the demands of the project.