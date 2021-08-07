# App03: Student Marks
## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade.  The application will then be able to calculate simple statistics and also calculate and display a student grade profile.
### Features
1. Output and display an application heading
2. Input a single mark for each of at least 10 students
3. Display a list of the students together with their mark and their grade
3. Calculate and display the mean mark, the minimum mark, and the maximum mark
4. Calculate and display a grade profile (the percentage of students obtaining each grade)     
5. A Mobile phone version of the App which can save, open and edit the student and their marks

[This is a key tutorial illustrating how to create an SQL Database from C# classes based on Contoso University](https://docs.microsoft.com/en-gb/aspnet/core/data/ef-mvc/intro?view=aspnetcore-5.0)     

[You can add a Google Chart to the Web Version](https://github.com/BNU-CO453/ConsoleApps15/wiki/Adding-Google-Charts)
![Google Pie Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03%20Pie%20Chart.jpg)

| Mark Range | Grade | Classification |
| :----: | :----: | ---- |
| 70-100 | A | First Class |
| 60-69 | B | Upper Second Class |
| 50-59 | C | Lower Second Class |
| 40-49 | D | Third Class |
| 0-39 | F | Fail |
## Design
### UML: Use Case Diagram (12 Marks)
![casediagram](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App03%20Testing/UML%20Diagram.JPG)
### UML: Class Diagram (16 Marks)
![classdiagram](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App03%20Testing/Class%20Diagram.JPG)
## Testing
### Example ScreenShots (36 Marks)
#### Option 1
![TestScreenshot](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App03%20Testing/Testing1.JPG)
#### Option 2
![TestScreenshot](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App03%20Testing/Testing2.JPG)
#### Option 3
![TestScreenshot](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App03%20Testing/Testing3.JPG)
#### Option 4
![TestScreenshot](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App03%20Testing/Testing4.JPG)
#### Option 5
![TestScreenshot](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App03%20Testing/Testing5.JPG)

### Results of Unit Testing (44 Marks)
![UnitTestingScreenshot](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App03%20Testing/UnitTesting.JPG)
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. To improve the quality of this work, I might have added a strategy to ensure just 1 student's imprint can be added
2. Another limitation is that I did exclude anything under an F (like an ungraded) for students that didn't hand anything in
3. The principal limitation of this code is that you can just add every one of the 10 student's marks without a moment's delay
4. There is an issue in some cases with the shade of the console remaining the stay tone as the heading/content
5. To work on this work, I might have added a technique to have the option to change and additionally eliminate a student's imprint