## Design
### UML Activity Diagram
![BMI Diagram](https://user-images.githubusercontent.com/114931648/222823832-5e871901-b5d0-4813-b3cc-07f541058243.png)

### UML Class Diagram
*The student should add a full class diagram here*
## Testing
### Console Screen Shots
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups      

![BMI screenshot 1 Metric](https://user-images.githubusercontent.com/114931648/222828044-d848f0fc-81b5-4007-ad78-02206895d9e3.png)
![BMI screenshot 2 Imperial](https://user-images.githubusercontent.com/114931648/222828325-06b5cff1-5851-4165-bde4-a3e0702ec78f.png)
       
### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box 
# Metric Tests (kg, m)
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight min | height = 1.625, weight = 45.5 | BMI = 17 |  |  |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 03 | Normal min | height = 1.625, weight = 50.0 | BMI = 18 |  |  |
| 04 | Normal max | height = 1.625, weight = 65.9 | BMI = 24 |  |  |
| 05 | Overweight min | height = 1.625, weight = 68.2 | BMI = 25 |  |  |
| 06 | Overweight max | height = 1.625, weight = 77.3 | BMI = 29 |  |  |
| 07 | Obese I min | height = 1.625, weight = 79.5 | BMI = 30 |  |  |
| 08 | Obese I max | height = 1.625, weight = 93.2 | BMI = 35 |  |  |
| 09 | Obese II min | height = 1.625, weight = 95.5 | BMI = 36 |  |  |
| 10 | Obese II max | height = 1.625, weight = 97.7 | BMI = 37 |  |  |
| 11 | Obese III min | height = 1.524, weight = 93.2 | BMI = 40 |  |  |
| 12 | Obese III max | height = 1.524, weight = 97.7 | BMI = 42 |  |  |

# Imperial Tests (lb, in)
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight min | height = 63.976inch + 5.4feet, weight = 100lbs + 7.143st | BMI = 17 | 9.20 |  |
| 02 | Underweight max | height = 63.976, weight = 105 | BMI = 18 |  |  |
| 03 | Normal min | height = 63.976, weight = 110 | BMI = 18 |  |  |
| 04 | Normal max | height = 63.976, weight = 145 | BMI = 24 |  |  |
| 05 | Overweight min | height = 63.976, weight = 150 | BMI = 25 |  |  |
| 06 | Overweight max | height = 63.976, weight = 170 | BMI = 29 |  |  |
| 07 | Obese I min | height = 63.976, weight = 175 | BMI = 30 |  |  |
| 08 | Obese I max | height = 63.976, weight = 205 | BMI = 35 |  |  |
| 09 | Obese II min | height = 63.976, weight = 210 | BMI = 36 |  |  |
| 10 | Obese II max | height = 63.976, weight = 215 | BMI = 37 |  |  |
| 11 | Obese III min | height = 60, weight = 205 | BMI = 40 |  |  |
| 12 | Obese III max | height = 60, weight = 215| BMI = 42 |  |  |


*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation