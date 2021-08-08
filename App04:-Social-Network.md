# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook are purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web-Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and the second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web-only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

You must add any images to an **images** folder (the HTML naming convention folder names start with lower case letters) inside of the www-root folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full-featured application.
## Features
The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with their comments and likes
4. Display all the posts for a date/time period (will have to be minutes in the console app)
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Design
### UML: Use Case Diagram (16 marks)
![Case Diagram](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App04%20Testing/UML%20Diagram.JPG)
### UML: Class Diagram (14 marks)
![Class Diagram](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App04%20Testing/Class%20Diagram.JPG)
## Testing (18 marks)
####[Test 1](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App04%20Testing/Test1.JPG)
####[Test 2](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App04%20Testing/Test2.JPG)
####[Test 3](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App04%20Testing/Test3.JPG)
####[Test 4]()
####[Test 5]()
####[Test 6](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App04%20Testing/Test%206.JPG)
####[Test 7](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App04%20Testing/Test%207.JPG)
####[Test 8]()
####[Test 9](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App04%20Testing/Test9.JPG)
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. There is by all accounts an issue in the event that you put a space after an individual's name that it doesn't appear to distinguish it is a similar individual
2. My last improvement would be to have a WebApps adaptation for this app to make it look and capacity better
3. There could be an alternative to erase the entirety of a client's posts
4. There could be a mistake taking care of several bits of code
5. There ought to be an alternative to add a user's name to the comments/likes