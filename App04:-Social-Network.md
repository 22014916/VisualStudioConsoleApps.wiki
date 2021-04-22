# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Features
The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with their comments and likes
4. Display all the posts for a date/time period
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Design
### UML: Use Case Diagram (16 marks)
*to be inserted by the student*
### UML: Class Diagram (14 marks)
*to be replaced by the student*
![Class Diagram](https://github.com/22014916/VisualStudioConsoleApps/blob/master/ConsoleAppProject/Images/Use%20Case%20Diagram.png)
## Testing (18 marks)

![Test 1](https://github.com/22014916/VisualStudioConsoleApps/blob/master/ConsoleAppProject/Images/Test%201.png)

![Test 2](https://github.com/22014916/VisualStudioConsoleApps/blob/master/ConsoleAppProject/Images/Test%202.png)

![Test 3](https://github.com/22014916/VisualStudioConsoleApps/blob/master/ConsoleAppProject/Images/Test%203.PNG)

![Test 4](https://github.com/22014916/VisualStudioConsoleApps/blob/master/ConsoleAppProject/Images/Test%204.PNG)

![Test 5](https://github.com/22014916/VisualStudioConsoleApps/blob/master/ConsoleAppProject/Images/Test%205.PNG)

![Test 6](https://github.com/22014916/VisualStudioConsoleApps/blob/master/ConsoleAppProject/Images/Test%206.PNG)

![Test 7](https://github.com/22014916/VisualStudioConsoleApps/blob/master/ConsoleAppProject/Images/Test%207.PNG)

*Just add Screen Shots that cover all of the  Tests listed under Testing (9 tests) use as few screen shots as possible*
### Black Box Testing

| 01 | Post a message | Enter Galimir and Hi | Display the message, the id of the post, the name of the user and also how long ago it was posted | the expected result was met, all the information was displayed | ok |

| 02 | Post an Image | Enter Galimir, Photo1.png and Sun | Should display the id of the post, username, how long ago, the filename and the caption of the post | the expected result was displayed on the screen | ok |

| 03 | Remove a post | 1 | The following post 1 has been removed! and the post will be displayed under that message | The following post 1 has been removed! the post was displayed under the message | ok |

| 04 | Display all posts | 4 | Should display only one posts | Displayed only one post with the ID of 2 | ok |

| 05 | Display by username | Galimir | Should display all posts with username Galimir | Displayed 2 posts with username Galimir | ok |

| 06 | Add a comment to a post | Hello | message hello should be added as a comment for post with ID1 | Comment Hello was added under that  post | ok |

| 07 | Like a post | like post with id 1 | like should be added | it says the post has 1 like | ok |

| 08 | Unlike a post | unlike post with id 1 | should remove the like that was added previously and not print a message for the amount of likes | did not print a message of the amount of likes | ok |

## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Add a web user interface.
2. Give the option for a private message function
3. Have an option to edit posts
4. Have an option to DM a user
5. Have the option to send friend invites & have friends

