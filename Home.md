# PicTac

## About the Development Process
This was the application I used to teach myself how to code. I got the idea of merging concepts from Snapchat and Instagram to form a social media app. With the help of tutorials, API documentation, Apple's Swift Documentation, and research through StackOverflow, I slowly taught myself the ins and outs of iOS development. 

## About the Application
The application allows users to follow one another and see their posts. At the 24 hour mark, posts are no longer able to be seen by users and are deleted from the data base permanently unless they are "Tacked" by the user with a simple press of a button. Posts are able to be rearranged to the user's desire. Profiles are able to be put on private. Users are allowed to like and comment on one another's post. 

## Special Frameworks and Features
This app uses a custom built camera that uses the AVFoundation framework to take pictures with the 16:9 ratio. Users are allowed to draw, zoom, and crop their pictures to perfect them before posting. Users are able to choose to record short videos to post as well with full zoom capability. 

## Backend
In order to minimize development time this application uses a Parse backend that is currently held up by Back4App.

## Application Design
All application design work was done by myself using the application Sketch. I do not have any formal training in UI design, but I try my best to keep the application clean, simple and aesthetically pleasing. Elements of the UI animate smoothly to and from their places.

### Application Icon
![PicTac Icon](https://github.com/tluke97/PicTac/blob/master/PicTac/images/iconApp%403x.png) 

## Future Adjustments
I plan to convert the project to use Google's Firestore to reduce costs of requests and improve response times through the use of a NoSQL structure instead of a SQL structure. There are also still aspects of the UI design that need to be perfected. Much of the code can be cleaned up by using more reusable code and functions.
