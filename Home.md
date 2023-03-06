# App01: Distance Converter
By: James Patrick Arellano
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

DistanceConverter:       

- MILES_TO_FEET: double       
- MILES_TO_METRES: double      
- FEET_TO_METRES: double       
- METRES_TO_FEET: double       
- fromUnit: DistanceUnits      
- toUnit: DistanceUnits        
- fromDistance: double         
- toDistance: double        

+ DistanceConverter()          
+ Run(): void                  
+ GetValidUnit(): DistanceUnits
+ ConvertDistance(): void      
+ GetConversionFactor(): double
+ PrintConversion(): void      


## Required Screen Shots
### Screen Shot 1 
One Sample Conversion with valid data


![Screen Shot](https://github.com/jmsptrck10/JamesCO453/blob/master/screenshot1.jpg)
### Screen Shot 2 
Entering an invalid distance. 


![Screen Shot](https://github.com/jmsptrck10/JamesCO453/blob/master/screenshot2.jpg)

This should show a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.
### Screen Shot 3
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.


![Screen Shot](https://github.com/jmsptrck10/JamesCO453/blob/master/screenshot3.jpg)

## Feature Testing
### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 4.0 | 10560 | 21120 | ok |
| 02 | Feet to Miles | feet = 36960 | 7.0 | 7.0 | ok |
| 03 | Miles to Metres | metres = 5.0 | 8046.7 | 8046.7 | ok |
| 04 | Metres to Miles | metres = 3218.69 | 2.0 | 2.0 | ok |
| 05 | Metres to Feet | metres = 2.0 | 9.84252 | 9.84252 | ok |
| 06 | Feet to Metres | feet = 35.664 | 2.0 | 0.006754545454545455 | ok |

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = -44 | Error Message & repeat | Error Message & repeat | ok |
| 02 | Invalid distance | miles = 10.m | Error Message & repeat | Error Message & repeat | ok |
| 03 | Invalid unit choice | choice = 4 | Error Message & & repeat | Error Message & & repeat | ok |

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Add input validation to the GetValidUnit method to prevent non-numeric values from being entered as unit choices.
2. Add support for converting between kilometers and yards as additional distance units.
3. Improve the output format of the conversion result to include commas for large numbers and a decimal point for fractional values.
4. Allow the user to convert multiple distances in a single session without having to restart the program each time.
5. Add a feature to allow the user to specify a precision for the conversion result, such as the number of decimal places to display.