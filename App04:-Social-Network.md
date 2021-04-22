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

![Use Case Diagram](https://github.com/22014916/VisualStudioConsoleApps/blob/master/ConsoleAppProject/Images/Use%20Case%20Diagram.png)

*to be inserted by the student*
### UML: Class Diagram (14 marks)
*to be replaced by the student*
![UML Class Diagram](https://github.com/22014916/VisualStudioConsoleApps/blob/master/ConsoleAppProject/Images/UML%20Class%20Diagram.png)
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
## Valid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Message post check| Hello |The message should be posted | The message was posted | ok|
| 02 | Photo post check | Cat.jpg/Cat | The photo should be posted | The photo was posted | ok |
| 03 | Remove Post | 1 | Post with ID should be removed | The post was removed | ok|
| 04 | Display all posts | 4 | All should post made should appear with their ID etc. | All posts were shown | ok |
| 05 | Display posts by a certain user | Author name of post  | The individual post should be shown | The post was shown | ok |
| 06 | Add Like | Enter ID of the post you would like to like (1) | The post should be liked | The post was liked | ok |
| 07 | Quit | 7 | The programme should close | The programme was closed | ok |
| 08 | Comment on Post | Enter in the Post ID ie (1) | The comment should be added | The comment was added | ok |
| 09 | Metric - Obese level 2 | 93.2kg 152.4cm | 35 | 36 | ok |

## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Add a web user interface.
2. Give the option for a private message function
3. Have an option to edit posts
4. Have an option to DM a user
5. Have the option to send friend invites & have friends

