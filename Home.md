# App01: Distance Converter
## Description
T
his app is a distance converter that allows the user to convert a distance between miles, feet and metres, using appropriate conversion factors.

## User Requirements 
### Basic Features (45%)

1. It outputs a heading with the name of the application and the name of the programmer.
2. It inputs any valid distance measured in miles
3. It converts that distance into feet
4. It outputs the equivalent distance in feet
5. It inputs a distance in feet and converts it to miles     
6. It inputs a distance in miles and converts it to metres     

The input and output accept numbers that include the decimal point.     
This app can use the fact that 1.0 miles is exactly 5280 feet.      
This app can use the fact that 1.0 miles contains 1609.34 metres     

### Advanced Features (75%)

 7. It prompts the user to select which unit to convert from (Miles, Feet or Metres)
 8. It prompts the user to select which unit to convert to (Miles, feet or Metres)
 9. It converts the distance entered into the distance using the selected units.
10. It outputs the distance in the two distance units.     
11. It outputs an error message when an invalid distance is entered
12. It outputs an error message when an invalid unit choice is entered

## UML Design
### Activity Diagram

Start
-> Display description of the app

-> Prompt user to select the unit to convert from

-> Get a valid unit from the user

-> Prompt the user to select the unit to convert to

-> Get a valid unit from the user

-> Prompt the user to enter the distance in the selected unit

-> Get distance from the user

-> Convert the distance to the selected unit

-> Display the converted distance

End

### Class Diagram
  +------------------------------------+
  |           DistanceConverter        |
  +------------------------------------+
  | - MILES_TO_FEET: double             |
  | - MILES_TO_METRES: double           |
  | - FEET_TO_METRES: double            |
  | - METRES_TO_FEET: double            |
  | - fromUnit: DistanceUnits           |
  | - toUnit: DistanceUnits             |
  | - fromDistance: double              |
  | - toDistance: double                |
  +------------------------------------+
  | + DistanceConverter()              |
  | + Run()                            |
  | + GetValidUnit(): DistanceUnits    |
  | + ConvertDistance()                |
  | + GetConversionFactor(): double    |
  | + PrintConversion()                |
  +------------------------------------+

  +------------------------------------+
  |         DistanceUnits              |
  +------------------------------------+
  | Miles                              |
  | Feet                               |
  | Metres                             |
  +------------------------------------+


## Required Screen Shots
### Screen Shot 1 
One Sample Conversion with valid data
*The student must replace this screen shot with a similar one containing their name.*

![Screen Shot](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01%203%20Conversion.png)
### Screen Shot 2 
Entering an invalid distance. 
This should show a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.
### Screen Shot 3
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.
### Screen Shot 4
Screen shots showing that the outstanding features are working

## Feature Testing
### Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.

![Unit Testing](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/UnitTests-App01.jpg)

*This screen shot needs replacing by the students own unit testing*

### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 2.0 | 10560 |  | |
| 02 | Feet to Miles | feet = 10560 | 2.0 |  | |
| 03 | Miles to Metres | metres = 2.0 | 3218.69 |  | |
| 04 | Metres to Miles | metres = 3218.69 | 2.0 |  | |
| 05 | Metres to Feet | metres = 2.0 | 6.56168 |  | |
| 06 | Feet to Metres | feet = 6.56168 | 2.0 |  | |

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat|  | |
| 02 | Invalid distance | miles = -50 | Error Message & repeat |  | |
| 03 | Invalid unit choice | choice = 55 | Error Message & & repeat |  | |

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation