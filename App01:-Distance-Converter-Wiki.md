## UML Design 
### Activity Diagram
![Wiki First](https://user-images.githubusercontent.com/114931648/222781974-f0e31585-f6e6-4ed9-afc4-d10852f3d93f.png)
### Class Diagram
![App01 Class Diagram](https://user-images.githubusercontent.com/114931648/222913915-08b06be5-6996-45c7-b20e-76cb988ffd5e.png)


## Required Screen Shots
### Screen Shot 1 
One Sample Conversion with valid data

![Screen shot 1 distance converter new](https://user-images.githubusercontent.com/114931648/222783622-ef306766-d2e7-41d3-9226-9b37ab067cd5.png)
### Screen Shot 4
Screen shots showing that the outstanding features are working
![Screen shot 4 new](https://user-images.githubusercontent.com/114931648/222808427-6099fa3d-3104-4e5a-85ea-1b5a015e2047.png)


### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 2.0 | 10560 | 10560 | |
| 02 | Feet to Miles | feet = 10560 | 2.0 | 2.0 | |
| 03 | Miles to Metres | miles = 2.0 | 3218.68 | 3218.68 | |
| 04 | Metres to Miles | metres = 3218.68 | 2.0 | 2.0 | |
| 05 | Metres to Feet | metres = 2.0 | 6.56168 | 6.56168 | |
| 06 | Feet to Metres | feet = 6.56168 | 2.0 | 2.0 | |
| 07 | Metres to Kilometres | metres = 9.0 | 0.009 | 0.009 | |
| 08 | Kilometres to Metres | kilometres = 6.7 | 6700 | 6700 | |
| 09 | Feet to Kilometres | Feet = 5.0 | 0.00152 | 0.00152 | |
| 10 | Kilometres to Feet | Kilometres = 13.6 | 44619 | 44619.422572 | |
| 11 | Miles to Kilometres | miles = 6.0 | 9.656 | 9.654 | |
| 12 | Kilometres to Miles | kilometres = 16 | 99.419 | 9.94406 | |
| 13 | Centimetres to Metres | centimetres = 45 | 0.45 | 0.45 | |
| 14 | Metres to Centimetres | metres = 11 | 1100 | 1100 | |
| 15 | Centimetres to Kilometres | centimetres = 32 | 0.00032 | 0.00032 | |
| 16 | Kilometres to Centimetres | kilometres = 4.6 | 460000 | 460000 | |
| 17 | Centimetres to Miles | centimetres = 278 | 0.00173 | 0.0017274954742597944 | |
| 18 | Miles to Centimetres | miles = 8.0 | 1287475.2 | 1287480 | |
| 19 | Centimetres to Feet | Centimetres = 64 | 2.09974 | 2.099737532808399 | |
| 20 | Feet to Centimetres | Feet = 12000 | 365760 | 365760 | |
| 21 | Metres to Milimetres | metres = 3.0 | 3000 | 3000 | |
| 22 | Milimetres to Metres | milimetres = 324 | 0.324 | 0.324 | |
| 23 | Milimetres to Kilometres | milimetres = 934 | 0.000934 | 0.000934 | |
| 24 | Kilometres to Milimetres | kilometres = 6.0 | 6000000 | 6000000 | |
| 25 | Centimetres to Milimetres | centimetres = 14 | 140 | 140 | |
| 26 | Milimetres to Centimetres | milimetres = 70 | 7 | 7 | |
| 27 | Miles to Milimetres | miles = 2.0 | 3218688 | 3218700 | |
| 28 | Milimetres to Miles | milimetres = 322 | 0.0002 | 0.0002 | |
| 29 | Milimetres to Feet | milimetres = 49732 | 163 | 163.1627 | |
| 30 | Feet to Milimetres | feet = 4.0 | 1219.2 | 1219.2 | |

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat| FormatException " Error Occured. " | |
| 02 | Invalid distance | miles = -50 | Error Message & repeat |  | |
| 03 | Invalid unit choice | choice = 55 | Error Message & & repeat | Invalid choice! message | |

## Evaluation
1. To allow the program to do more than 1 conversion when running.
2. Creating a web page for users to choose which console they would like to use. 
3. Prompt the user to run again when inputting an invalid unit or distance. 
4. Improving my coding, and learning to Refactore more bits of it. 
5. Creating a user interface. 
