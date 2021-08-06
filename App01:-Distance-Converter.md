# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example, it will convert a distance measured in miles into the same distance measured in feet.
## Features Stage 1
The application should:-
1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
The input and output should accept numbers that include the decimal point, and this app can use the fact that 1.0 miles are exactly 5280 feet.
## Features Stage 2
The application should:-
1. Output a heading with the name of the application and the name of the programmer.
2. Input miles and convert it to feet.
3. Input feet and convert it to miles
4. Input miles and convert them to meters
This app can use the fact that 1.0 miles contain 1609.34 meters
## Features Stage 3
The Application should:
1. Output a heading with the name of the application and the name of the programmer.
2. Prompt the user to select which unit to convert from (Miles, Feet, or Metres)
3. Prompt the user to select which unit to convert to (Miles, feet, or Metres)
4. Convert the distance entered into the distance using the selected units.
5. Output the distance in the to distance units.     
6. A Mobile Phone App version of the converter
## Design: UML Activity Diagram
### Stage 1
![Activity Diagram](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App01%20Testing/UML%20Diagram.JPG)
## Design: UML Class Diagram (10 Marks)
*The student should add a Class diagram of the completed App01 here*
![App01 Class Diagram](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App01%20Testing/Class%20Diagram.JPG)
This diagram was created in Visual Studio, but it is a feature that must be added during installation (Visual Studio Page).  The relationships (associations) must be added using the toolbox.  In doing that it adds more code to your classes.  Visual Paradigm is better.

## Console Testing: Screen Shots (16 Marks)
![Screen Shot](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App01%20Testing/TestingScreenshot1.JPG)
![Screen Shot](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App01%20Testing/TestingScreenshot2.JPG)
![Screen Shot](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App01%20Testing/TestingScreenshot3.JPG)
## Unit Testing (24 Marks)
![Unit Testing](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App01%20Testing/UnitTestingScreenshot.JPG)

*This screenshot needs replacing by the students own unit testing*
## Web App ScreenShots (16 Marks)
*A screenshot of the Web App version of the distance converter should be placed here*
## Testing: Black Box (30 Marks)
## Valid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| [01](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App01%20Testing/TableTest01.JPG) | Miles to Feet | miles = 1.0 | 5280 | 5280 | ok |
| [02](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App01%20Testing/TableTest02.JPG)| Miles to Feet | miles = 2.0 | 10560 | 10560 | ok |
| [03](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App01%20Testing/TableTest03.JPG)| Feet to Miles | feet = 5280 | 1.0 | 1.0 | ok |
| [04](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App01%20Testing/TableTest04.JPG)| Feet to Miles | feet = 10560 | 2.0 | 2.0 | ok |
| [05](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App01%20Testing/TableTest05.JPG)| Miles to Metres | miles = 1.0 | 1609.34 | 1609.34 | ok |
| [06](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App01%20Testing/TableTest06.JPG)| Miles to Metres | miles = 1.0 | 3218.69 | 3218.69 | ok |
| [07](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App01%20Testing/TableTest07.JPG)| Metres to Miles | metres = 1609.34 | 1.0 | 1.0 | ok |
| [08](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App01%20Testing/TableTest08.JPG)| Meters to Miles | metres = 3218.69 | 2.0 | 2.0 | ok |
| [09](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App01%20Testing/TableTest09.JPG)| Metres to Feet | metres = 1.0 | 3.28084 | 3.28084 | ok |
| [10](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App01%20Testing/TableTest10.JPG)| Metres to Feet | metres = 2.0 | 6.56168 | 6.56168 | ok |
| [11](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App01%20Testing/TableTest11.JPG)| Feet to Metres | feet = 3.28084 | 1.0 | 1.0 | ok |
| [12](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App01%20Testing/TableTest12.JPG)| Feet to Metres | feet = 6.56168 | 2.0 | 2.0 | ok |

## Invalid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message |  | |
| 02 | Invalid unit | choice = 55 | Error Message |  | |
| 03 | Invalid number | choice = "miles" | Error Message |  | |
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. The code could be more efficient
2. There is no web application version of the program
3. Improvement, Extension, or limitation
4. The program could display a more accurate calculation output 
5. There is only 3 conversion options to chose from, an improvement would be to add more distance units such as yards, centimeters, millimeters etc