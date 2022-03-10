# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.

## Basic Features (aprox. 45%)
1. Output a heading and a introduction explaining the application
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
4. Outputs the WHO (World Health Organisation) weight status as illustrated below

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |

## Advanced Features (75%)
6. Allows users a choice of imperial units or metric units 
7. Add code to your project so that the use can choose between App01 and App02
8. Displays a message explaining to BAME groups their extra risks.

**Imperial Units:** weight in stones and pounds, height in feet and inches    
**Metric Units:** weight in Kilograms, height in metres

![Imperial BMI Units](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Classification%20Imperial.png)

## Outstanding Features (85%)
9. A Mobile Phone App version of the calculator or
10. Adding adjustments for BAME, and Children

## Design
### UML Activity Diagram
Here is the UML Activity Diagram for App2 BMI Calculator:
![UML diagram](https://github.com/Milena002/Milena-Console-Apps/blob/master/ConsoleAppProject/Images/diagram_app2.png)

### UML Class Diagram (10 Marks)
Here is the UML Class Diagram for App2 BMI Calculator:
![UML class diagram](https://github.com/Milena002/Milena-Console-Apps/blob/master/ConsoleAppProject/Images/class_diagram_app2.png)
## Testing
### Console Screen Shots
Here is screenshot from console what the app working:
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups   
 

   

![BMI Calculator](https://github.com/Milena002/Milena-Console-Apps/blob/master/ConsoleAppProject/Images/bmicalculator.png)    


### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box **OR** Unit Tests 
#Metric units black box testing: (height in metres , weight in kilograms)
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|----------------------------|------------|------|------|
| 01 | Underweight min | height = 1.625, weight = 45.5 | BMI = 17 | BMI=17.23~17 | OK |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 | BMI=17.84 ~18| OK |
| 03 | Normal weight min | height = 1.676, weight = 54.5 | BMI = 19 | BMI=19.40~19   | OK |
| 04 | Normal weight max | height = 1.676, weight = 69.1 | BMI = 24.9 | BMI=24.60     | OK |
| 05 | Overweight min | height = 1.625, weight = 68.2 | BMI = 25 | BMI= 25.83    | OK |
| 06 | Overweight max | height = 1.625, weight = 78.1 | BMI = 29.9 | BMI=29.8     | OK |
| 07 | Obese class I min | height = 1.6, weight = 77.3| BMI = 30 | BMI=30.2     | OK |
| 08 | Obese class I max | height = 1.6, weight = 89 | BMI = 34.9 | BMI= 34.77    | OK |
| 09 | Obese class II min | height = 1.549, weight = 84.3| BMI = 35 | BMI= 35.13   | OK |
| 10 | Obese class II max | height = 1.549, weight = 95.5 | BMI = 39.9 | BMI=  39.80   | OK |
| 11 | Obese class III min| height = 1.524, weight = 93.4 | BMI = 40.0 | BMI=40.21     | OK |
| 12 | Obese class III max | height = 1.524, weight = 100.0 | BMI = 43 | BMI= 43.06   | OK |

#Universal units black box testing: (height in feet, weight in  stones and pounds)
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight min | height = 5.4 , weight = 7.2| BMI = 17 | BMI=17.23 | OK |
| 02 | Underweight max | height = 5.4 , weight = 7.7 | BMI = 18 | BMI=17.84 | OK |
| 03 | Normal weight min | height = 5.6, weight = 8.8| BMI = 18.5 | BMI=19.37   | OK |
| 04 | Normal weight max | height = 5.6, weight = 11.0 | BMI = 24.9 | BMI= 24.85    | OK |
| 05 | Overweight min | height = 5.4, weight = 10.10| BMI = 25 | BMI= 25.74   | OK |
| 06 | Overweight max | height = 5.4, weight = 12.3| BMI = 29.9 | BMI= 29.35    | OK |
| 07 | Obese class I min | height = 5.3, weight = 12.2| BMI = 30 | BMI=  30.11   | OK |
| 08 | Obese class I max | height = 5.3, weight = 14.1| BMI = 34.9 | BMI= 34.89    | OK |
| 09 | Obese class II min | height = 5.1, weight = 13.3| BMI = 35 | BMI=34.95     | OK |
| 10 | Obese class II max | height = 5.1, weight = 15.3 | BMI = 39.9 | BMI= 40.24    | OK |
| 11 | Obese class III min| height = 5.0, weight =14.10  | BMI = 40.0 | BMI=40.23     | OK |
| 12 | Obese class III max | height = 5.0, weight = 15.7 | BMI = 42.5 | BMI=  42.38   | OK |

*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Mobile version of application and front-end.
2. More options to calculate BMI for kids or older people.
3. Calculate BMI by gender and sport actvity. 
4. More feedback about health information after calculating BMI, for example "Your BMI is Obese class I, You should go to the doctor or ask Dietician for a diet plan."
5. More universal and generalised methods for every people.