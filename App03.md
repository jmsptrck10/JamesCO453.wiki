# App03: Student Marks
 By: James Patrick Arellano
## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade.  The application will then be able to calculate simple statistics and also calculate and display a student grade profile.
## Basic Features
1. Output and display an application heading
2. Input a single mark for each of at least 10 students
3. Display a list of the students together with their mark and their grade
## Advanced Features
4. Calculate and display the mean mark, the minimum mark and the maximum mark
5. Calculate and display a grade profile (the percentage of students obtaining each grade)     

| Mark Range | Grade | Classification |
| :----: | :----: | ---- |
| 70-100 | A | First Class |
| 60-69 | B | Upper Second Class |
| 50-59 | C | Lower Second Class |
| 40-49 | D | Third Class |
| 0-39 | F | Fail |
## Design
### Activity Diagram
                         +----------------+
                         | Start Program  |
                         +----------------+
                                 |
                                 |
                                 v
                         +----------------+
                         | Output Heading |
                         +----------------+
                                 |
                                 |
                                 v
                        +----------------+
                        |   User Input   |
                        +----------------+
                                 |
                                 |
                        +---------------+
                        |Validating User|
                        +---------------+
                                 |
                         (Input is Valid?)
                                 |
                       +---------+----------+
                        | Yes, Continue     |
                        | to Options Menu   |
                       +---------+----------+
                                 |
                                 |
                          +---------+----------+
                          | No, Show Error     |
                          |  and Try Again     |
                          +---------+----------+
                                    |
                                    |
                       +---------------+---------------+
                       |   User Selects Option           |
                       +---------------+---------------+
                                    |
                                    |
                      +-----------------+---------------+
                      |   Input Student Marks            |
                      +-----------------+---------------+
                                    |
                          (10 Marks Entered or "end")
                                    |
                         +--------------+----------------+
                         |Invalid Input |Add Student Record|
                         | or End Loop  |  to List         |
                         +--------------+----------------+
                                    |
                                    |
                      +-----------------+---------------+
                      |  Output All Student Marks         |
                      +-----------------+---------------+
                                    |
                                    |
                      +-----------------+---------------+
                      | Calculate and Output Statistics   |
                      +-----------------+---------------+
                                    |
                                    |
                      +-----------------+---------------+
                      | Output Grade Profile              |
                      +-----------------+---------------+
                                    |
                                    |
                      +----------------+
                      |   End Program  |
                      +----------------+



### Class Diagram 

+----------------+
|  StudentGrades |
+----------------+
| - MinMark: int  |
| - MaxMark: int  |
| - students: List<(string, int, Grades)> |
+----------------+
| + Run(): void   |
| - ReadOption(): int |
| - InputMarks(): void |
| - OutputMarks(): void |
| - OutputStats(): void |
| + GetGrade(mark: int): Grades |
| + GetGradeDescription(grade: Grades): string |
| + GetGradeSymbol(grade: Grades): string |
+------------------+

+--------+
| Grades |
+--------+
| - grade: int |
+--------+
| + A: Grades |
| + B: Grades |
| + C: Grades |
| + D: Grades |
| + F: Grades |
+--------+


## Testing
## Console Screen Shots
### Console Main Menu
![App03MainMenu](https://github.com/jmsptrck10/JamesCO453/blob/master/Main%20Menu%201.jpg)
### Student Grade Calculator Menu
![App03SGC](https://github.com/jmsptrck10/JamesCO453/blob/master/SGC%20Menu%202.jpg)
### Input Marks
![App03InputMarks](https://github.com/jmsptrck10/JamesCO453/blob/master/Input%20Marks%203.jpg)
### Output Marks
![App03OM](https://github.com/jmsptrck10/JamesCO453/blob/master/Output%20Marks%204.jpg)
### Output Stats
![App03OS](https://github.com/jmsptrck10/JamesCO453/blob/master/Output%20Stats%205.jpg)
### Output Grade Profile
![App03OGP](https://github.com/jmsptrck10/JamesCO453/blob/master/Output%20Grade%20Profile%206.jpg)
### Exit
![App03E](https://github.com/jmsptrck10/JamesCO453/blob/master/Exit%207.jpg)
### Invalid Input
![App03II](https://github.com/jmsptrck10/JamesCO453/blob/master/Invalid%20(7).jpg)

![App03](https://github.com/jmsptrck10/JamesCO453/blob/master/Invalid%20(words).jpg)

![App03](https://github.com/jmsptrck10/JamesCO453/blob/master/Invalid%20Input%20Marks.jpg)

## Black Box
### Valid Black Box

Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments
-- | -- | -- | -- | -- | --
01 | Add valid marks | 45, 34, 78, 76, 45, 76, 34, 56, 34, 56 | true | true | ok
02 | Output all student marks | 2 | Displayed student's no. , mark, and grade | Displayed student's name, mark, and grade | ok
03 | Output stats | 3 | Displayed max, min, mean, and grade profile | Displayed max, min, mean, and grade profile | ok
04 | Output grade profile | 4 | Displayed the number and percentage of students in each grade boundary | Displayed the number and percentage of students in each grade boundary | ok

### Invalid Black Box

Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments
-- | -- | -- | -- | -- | --
05 | Invalid Option | 6 | Invalid option "6", please try again. | Invalid option "6", please try again. | ok
06 | Invalid Input Marks | Input Marks | Error: 'Input Marks' is not a number, please try again. | Error: 'Input Marks' is not a number, please try again. | ok
07 | Invalid Input Marks | A | Error: invalid mark 'A', please try again. | Error: invalid mark 'A', please try again. | ok
08 | Invalid Input Marks | -23 | Error: invalid mark '-23', please try again. | Error: invalid mark '-23', please try again. | ok
09 | Invalid Input Marks | First Class | Error: invalid mark 'First Class', please try again. | Error: invalid mark 'First Class', please try again. | ok



## Evaluation
1. Allow the user to enter the minimum and maximum marks when running the program.
2. Add a feature to save the entered data to a file.
3. Implement a feature to import data from a file.
4. Allow the user to search for a specific student's grade using their name.
5. Add a feature to generate a report that lists the students who achieved each grade.