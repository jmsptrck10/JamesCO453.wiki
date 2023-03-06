# App02: Body Mass Index Calculator
By: James Patrick Arellano
## Description
This application calculates the Body Mass Index (BMI) of a person and determines their weight status based on the calculated BMI value. It prompts the user to enter their weight and height in either metric or imperial units, and it provides recommendations for people who are classified as overweight or obese.

## Basic Features 
1. Provide a heading and introduction that describes the purpose of the application.
2. Request the user to input their weight and height.
3. Compute the user's BMI value using the formula:
BMI = (weight in kg) / (height in metres)<sup>2</sup>.
4. Present the user with the weight status recommended by the World Health Organization (WHO) based on their BMI calculation.

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |

## Advanced Features 
5. Users can choose between imperial or metric units for measurements such as weight and height.       
**Imperial Units:** weight in stones and pounds, height in feet and inches    
**Metric Units:** weight in Kilograms, height in metres
6. The application calculates the user's BMI and displays the result in either imperial or metric units.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
7. Add code to my project so that the user can choose between App01 and App02
8. The application displays a message to inform BAME groups of their increased risk factors.
9. When an invalid number is entered, the application outputs an error message.
10. If an invalid choice is made, the application will display an error message.

![Imperial BMI Units](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Classification%20Imperial.png)

## Design
### UML Activity Diagram
Start -> OutputHeading() -> ChooseUnits() -> InputWeight(unitChoice) -> InputHeight(unitChoice)
-> CalculateBMI(unitChoice) -> CalculateWeightStatus(bmi) -> OutputBMI(bmi) -> OutputWeightStatus(weightStatus)
-> CheckBMIWarnings() -> End.
### UML Class Diagram 
*The student should add a full class diagram here*
## Testing
### Console Screen Shots
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace this example console screen shot*    

![BMI Calculator](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Console-BMI.jpg)    

### Web Screen Shots 
*Please replace or remove these web example screen shots*    

<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Input.jpg" width="400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Menu.jpg" width=400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Output.jpg" width=400" />     
    
### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box **OR** Unit Tests 
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight min | height = 1.625, weight = 45.5 | BMI = 17 |  |  |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 03 | Underweight min | height = 1.625, weight = 45.5 | BMI = 17 |  |  |
| 04 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 05 | Underweight min | height = 1.625, weight = 45.5 | BMI = 17 |  |  |
| 06 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 07 | Underweight min | height = 1.625, weight = 45.5 | BMI = 17 |  |  |
| 08 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 09 | Underweight min | height = 1.625, weight = 45.5 | BMI = 17 |  |  |
| 10 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 11 | Underweight min | height = 1.625, weight = 45.5 | BMI = 17 |  |  |
| 12 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 13 | Underweight min | height = 1.625, weight = 45.5 | BMI = 17 |  |  |
| 14 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 15 | Underweight min | height = 1.625, weight = 45.5 | BMI = 17 |  |  |
| 16 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 17 | Underweight min | height = 1.625, weight = 45.5 | BMI = 17 |  |  |
| 18 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 19 | Underweight min | height = 1.625, weight = 45.5 | BMI = 17 |  |  |
| 20 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 21 | Underweight min | height = 1.625, weight = 45.5 | BMI = 17 |  |  |
| 22 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 23 | Underweight min | height = 1.625, weight = 45.5 | BMI = 17 |  |  |
| 24 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |

*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation