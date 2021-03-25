# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.
## Features
1. Output a heading and a introduction explaining the application
1. Allow the use a choice of imperial (weight in stones and pounds, height in feet and inches) or metric units (weight in Kg, and height in metres)
2. Prompts the use to enter their weight and height.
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
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02_ActivityDiagram.jpg)
### UML Class Diagram (10 Marks)
![UML Class Diagram](https://github.com/22014916/VisualStudioConsoleApps/blob/master/ConsoleAppProject/Images/UML%20CLASS%20DIAGRAM%20BMI.PNG)
## Testing
### Console Screen Shots (12 Marks)
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace these examples*    
![BMI Calculator METRIC](https://github.com/22014916/VisualStudioConsoleApps/blob/master/ConsoleAppProject/Images/Testing%20Screenshit.PNG)

![BMI Calculator IMPERIAL](https://github.com/22014916/VisualStudioConsoleApps/blob/master/ConsoleAppProject/Images/Testing%20IMPERIALL.PNG) 
   
### Web Screen Shots (12 Marks)
*Please replace these examples* 

![Web Interface 1.0](https://github.com/22014916/VisualStudioConsoleApps/blob/master/ConsoleAppProject/Images/Web%20Interface%201.0.PNG)   

![Web Interface 2.0](https://github.com/22014916/VisualStudioConsoleApps/blob/master/ConsoleAppProject/Images/Web%20interface%202.0.PNG)  

### BMI Chart Used
![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)
### Black Box **OR** Unit Tests (48 Marks)
*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*

## Valid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Metric - Underweight | 45.5kg 157.4cm | 18 | 18 | ok|
| 02 | Metric - Underweight | 68.2kg 193cm | 18 | 18 | ok |
| 03 | Metric - Healthy | 45.5kg 152.4cm | 19 | 19 | ok|
| 04 | Metric - Healthy | 90.9kg 193cm | 24 | 24 | ok |
| 05 | Metric - Overweight | 59.1kg 152.4cm | 25 | 25 | ok |
| 06 | Metric - Overweight | 97.7kg 193cm | 29 | 29 | ok |
| 07 | Metric - Obese | 70.5kg 152.4cm | 30 | 30 | ok |
| 08 | Metric - Obese | 97.7kg 180.3cm | 34 | 34 | ok |
| 09 | Metric - Obese level 2 | 93.2kg 152.4cm | 35 | 36 | ok |
| 10 | Metric - Obese level 2 | 97.7kg 154.9cm | 39 | 39 |  ok |
| 11 | Metric - Obese level 3 | 93.2kg 152.4cm | 40 | 40 | ok |
| 12 | Metric - Obese level 3 | 97.7kg 154.9cm | 42 | 42 | ok |
| 13 | Imperial - Underweight | 100lbs 62inch | 18 | 18 | ok |
| 14 | Imperial - Underweight | 150lbs 76inch | 18 | 18 | ok |
| 15 | Imperial - Healthy | 100lbs 60inch | 19 | 19 | ok |
| 16 | Imperial - Healthy | 200lbs 76inch | 24 | 24 | ok |
| 17 | Imperial - Overweight | 130lbs 60inch | 25 | 25 | ok |
| 18 | Imperial - Overweight | 215lbs 72inch | 29 | 29 | ok  |
| 19 | Imperial - Obese | 215lbs 71inch | 30 | 30 | ok |
| 20 | Imperial - Obese | 175lbs 60inch | 34 | 34 | ok |
| 21 | Imperial - Obese level 2 | 215lbs 65inch | 35 | 35 | ok |
| 22 | Imperial - Obese level 2 | 200lbs 60inch | 39 | 39 | ok |
| 23 | Imperial - Obese level 3 | 215lbs 61inch | 40 | 40 | ok |
| 24 | Imperial - Obese level 3 | 215lbs 60inch | 42 | 42 | ok |
| 25 | Metric - Too small entered weight KG | 10 | error | error | ok |
| 26 | Metric - Too high entered weight KG | 1000 | error | error | ok |
| 27 | Metric - Too small entered height Metres | 0.5 | error | error | ok |
| 28 | Metric - Too high entered height Metres | 1000 | error | error | ok |
| 29 | Imperial - Too small entered weight stones | 1 | error | error | ok |
| 30 | Imperial - Too high entered weight stones | 1000 | error | error | ok |
| 31 | Imperial - Too small entered weight pounds | 5 | error | error | ok |
| 32 | Imperial - Too high entered weight pounds | 1000 | error | error | ok |
| 33 | Imperial - Too small entered height feet | 2 | error | error | ok |
| 34 | Imperial - Too high entered height feet | 1000 | error | error | ok |

## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*

1. An improvement to the BMI Calculator would be to include gender in it. A limitation to this will be that the BMI doesn't take in accordance with a person's muscle mass so athletes and people with a large muscle mass would have a problem of the BMI giving them an Overweight output as their BMI.

2. An improvement would be to add the user's ethnic group. A limitation is that it isn't very user-friendly and will crash the system if entered in not appropriate inputs.

3. An improvement would be for the user to be able to input add their age, A limitation of the BMI is for a full analysis of health risk, a clinical evaluation including BMI, the distribution of body fat, waist/hip ratio, clinical status, and family history should be taken into account and the BMI does not do that.

4. An improvement would be to add an option for the user's activity level. Such as Inactive(30min exercise weekly) Moderate active(60min exercise weekly) and Active(Over a 1hour of exercise weekly) etc. 

5. An improvement can be to add a reset function to so if the user wanted to redo their inputs they could. Another limitation of the app is that it doesn't take in other genders.