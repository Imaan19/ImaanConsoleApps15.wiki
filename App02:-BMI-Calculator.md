# Description
**This is a BMI Calculator that calculates the BMI of the user and outputs the BMI as well as which weight class they belong in.**

## Design
### UML Activity Diagram
![BMI Diagram](https://user-images.githubusercontent.com/114931648/222823832-5e871901-b5d0-4813-b3cc-07f541058243.png)

### UML Class Diagram
![BMI Class Diagram](https://user-images.githubusercontent.com/114931648/222913646-f319c00e-4fca-40e2-a147-7660c2148933.png)

## Testing
### Console Screen Shots
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups      

![BMI screenshot 1 Metric](https://user-images.githubusercontent.com/114931648/222828044-d848f0fc-81b5-4007-ad78-02206895d9e3.png)
![BMI screenshot 2 Imperial](https://user-images.githubusercontent.com/114931648/222828325-06b5cff1-5851-4165-bde4-a3e0702ec78f.png)
![Screen shot BMI Invalid Choice](https://user-images.githubusercontent.com/114931648/222844633-cae7eefa-04b2-444a-9c4c-c4ecb149bdc2.png)
![Invalid Number 2](https://user-images.githubusercontent.com/114931648/222845015-ec9a68c2-3ff5-4274-ae2e-23edbf97831b.png)


       
### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box 
# Metric Tests (kg, m)
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight min | height = 1.625, weight = 45.5 | BMI = 17 | 17.23 |  |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 | 17.84 |  |
| 03 | Normal min | height = 1.625, weight = 50.0 | BMI = 18 | 18.93 |  |
| 04 | Normal max | height = 1.625, weight = 65.9 | BMI = 24 | 24.96 |  |
| 05 | Overweight min | height = 1.625, weight = 68.2 | BMI = 25 | 25.83 |  |
| 06 | Overweight max | height = 1.625, weight = 77.3 | BMI = 29 | 29.27 |  |
| 07 | Obese I min | height = 1.625, weight = 79.5 | BMI = 30 | 30.11 |  |
| 08 | Obese I max | height = 1.625, weight = 93.2 | BMI = 35 | 35.29 |  |
| 09 | Obese II min | height = 1.625, weight = 95.5 | BMI = 36 | 36.17 |  |
| 10 | Obese II max | height = 1.625, weight = 97.7 | BMI = 37 | 37 |  |
| 11 | Obese III min | height = 1.549, weight = 97.7 | BMI = 40 | No Output |  |
| 12 | Obese III max | height = 1.524, weight = 97.7 | BMI = 42 | No Output |  |

# Imperial Tests (lb, in)
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight min | height = 63.976, weight = 100 | BMI = 17 | 17.71 |  |
| 02 | Underweight max | height = 63.976, weight = 105 | BMI = 18 | 18.60 |  |
| 03 | Normal min | height = 63.976, weight = 110 | BMI = 18 | 19.48 |  |
| 04 | Normal max | height = 63.976, weight = 145 | BMI = 24 | 25.68 |  |
| 05 | Overweight min | height = 63.976, weight = 150 | BMI = 25 | 26.57 |  |
| 06 | Overweight max | height = 63.976, weight = 170 | BMI = 29 | 30.11 |  |
| 07 | Obese I min | height = 63.976, weight = 175 | BMI = 30 | 31.00 |  |
| 08 | Obese I max | height = 63.976, weight = 205 | BMI = 35 | 36.31 |  |
| 09 | Obese II min | height = 63.976, weight = 210 | BMI = 36 | 37.20 |  |
| 10 | Obese II max | height = 63.976, weight = 215 | BMI = 37 | 38.08 |  |
| 11 | Obese III min | height = 60, weight = 205 | BMI = 40 | No Output |  |
| 12 | Obese III max | height = 60, weight = 215 | BMI = 42 | No Output |  |


## Evaluation
1. Add a message for children.
2. Hosting a web page for users to use the BMI Calculator
3. Refactoring more bits of my code to make it more simple. 
4. Create a graphical user interface. 
5. Create a phone app version of the calculator. 