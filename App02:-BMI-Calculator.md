# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease, and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian, and other minority ethnic groups.
## Features
1. Output a heading and an introduction explaining the application
1. Allow the use a choice of imperial (weight in stones and pounds, height in feet and inches) or metric units (weight in Kg, and height in meters)
2. Prompts the user to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
4. Outputs the WHO (World Health Organisation) weight status as illustrated below
5. Displays a message explaining to BAME groups their extra risks.
6. A Mobile Phone App version of the calculator

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |
## Design
### UML Activity Diagram
![Activity Diagram](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App02%20Testing/UML%20Diagram.JPG)
### UML Class Diagram (10 Marks)
![Class Diagram](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App02%20Testing/Class%20Diagram.JPG)
## Testing
### Console Screen Shots (12 Marks)
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

![BMI Calculator](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App02%20Testing/ConsoleTesting1.JPG)    
![BMI Calculator](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App02%20Testing/ConsoleTesting2.JPG)

### BMI Chart Used
![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box **OR** Unit Tests (48 Marks)
*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*

#### Black Box Testing For Functionality
![TestTableFunctionality](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App02%20Testing/1.%20BlackBox%20Test%20Table.JPG)

[Functionality Test 1](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App02%20Testing/1.%20BlackBoxTest1.JPG)

[Functionality Test 2 and 3](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App02%20Testing/1.%20BlackBoxTest2%2B3.JPG)

[Functionality Test 4, 5 and 6](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App02%20Testing/1.%20BlackBoxTest4%2B5%2B6.JPG)

[Functionality Test 7, 8, 9, 10 and 11](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App02%20Testing/1.%20BlackBoxTest7-11.JPG)

[Functionality Test 12](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App02%20Testing/1.%20BlackBoxTest12.JPG)

#### Black Box Testing for BMI Calculator
![TestTableCalculator](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App02%20Testing/2.%20blackboxcalculationtesttable.JPG)

[Test 1](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App02%20Testing/blackboxcalculationtest1.JPG) 

[Test 2](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App02%20Testing/blackboxcalculationtest2.JPG)

[Test 3](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App02%20Testing/blackboxcalculationtest3.JPG) 

[Test 4](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App02%20Testing/blackboxcalculationtest4.JPG) 

[Test 5](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App02%20Testing/blackboxcalculationtest5.JPG) 

[Test 6](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App02%20Testing/blackboxcalculationtest6.JPG) 

[Test 7](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App02%20Testing/blackboxcalculationtest7.JPG) 

[Test 8](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App02%20Testing/blackboxcalculationtest8.JPG) 

[Test 9](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App02%20Testing/blackboxcalculationtest9.JPG) 

[Test 10](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App02%20Testing/blackboxcalculationtest10.JPG) 

[Test 11](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App02%20Testing/blackboxcalculationtest11.JPG) 

[Test 12](https://github.com/AChorlton/ConsoleApp15/blob/master/ConsoleAppProject/Images/App02%20Testing/blackboxcalculationtest12.JPG)
  
### Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. The user is only able to input data about themselves in preset units, alternatively, the program could be set up so that the user is able to enter their data as any unit of measurement regardless of it being imperial units or metric units. The program would then just have to convert those units into one baseline set of units so that it can then calculate the user's BMI. 
2. There could be a description of what the program does once the user has chosen the one that they want to use. For instance, if the user chose the BMI after opening the program and typing in '2' to select the BMI calculator, the program would then display a description of what this part of the app does which would be displayed at the top of the screen.
3. There could be a go-back process within the BMI section that would allow the user to go back to a section of the calculator if they had input their data wrong so that they could correct their mistake and then receive an accurate BMI output. 
4. Rather than just a warning message directed towards BAME groups the warning could be followed up with an explanation of what complications and risks that these groups could face with a too high or too low BMI result
5. There should be an option to select whether or not the user is a member of a BAME group, therefore after receiving their BMI result they could then receive the warning and explanations into the risks that they could face.