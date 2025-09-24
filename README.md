# Programming Assignment 4
#### Deadline: September 24, 2025
## I. Intended Learning Outcomes:
  1. To identify the codes and functions needed in cleaning and visualizing data
  2. To be able to apply and use the different codes and functions in creating a Python program that will be used in data wrangling and data visualization
  
## II. Instructions:
  Download the ECE Board Exam 2 dataset found on this link: bit.ly/ECEBoardExamDataset and write a Python script/code in the Jupyter Notebook to do the given problems. You may submit your Jupyter notebook in the dedicated submission bin.
## III. Problems:
  #### 1.) ECE BOARD EXAM PROBLEM 1:  
  Using data wrangling and data visualization technique withstorytelling, analyze the data and present different (i) data frames; and (ii) visuals using the dataset given.

Example: Create the following data frames based on the format provided: Example: Vis = [“Name”, “Gender”, “Track”, “Math<70”]; hometown is constant as Visayas

Output of Example:

<img width="767" height="131" alt="Image" src="https://github.com/user-attachments/assets/5d49261f-d207-4e33-b64c-8049e892c489" />


a.) Filename: Instru = [“Name”, “GEAS”, “Electronics >70”]; where track is constant as Instrumentation and hometown Luzon
      
b.) Filename: Mindy = [ “Name”, “Track”, “Electronics”, “Average >=55”]; where hometown is constant as Mindanao and gender Female
  #### 2.) ECE BOARD EXAM PROBLEM 2: 
  Create a visualization that shows how the different features contributes to average grade. Does chosen track in college, gender, or hometown contributes to a higher average score? 
## IV. Answers and Explanation:
### ECE BOARD EXAM PROBLEM 1: 
#### Example:
<img width="530" height="389" alt="Image" src="https://github.com/user-attachments/assets/429d8e75-cc68-4b13-af68-e6f9633352b5" />

This is to show the code and output of the sample problem in ECE BOARD EXAM PROBLEM 1.
#### a.)
<img width="575" height="414" alt="Image" src="https://github.com/user-attachments/assets/5a357965-f39f-48cb-81c3-8dd9fa84d4a7" />

Import the pandas library as pd to load and filter data from an Excel file named "board2.xlsx". It first reads the file into a DataFrame called "boards". Then, it applies ".loc[ ]" filter condition to extract only the rows where the "Track" is fixed as "Instrumentation", the "Hometown" is "Luzon", and the "Electronics" score is greater than 70. From the filtered data, it selects only three columns, specifically, "Name", "GEAS", and "Electronics". The result is stored in a new DataFrame named "Instru", which is then displayed. This output shows only the students who meet all the specified conditions, along with their GEAS and Electronics scores.
#### b.)
<img width="823" height="515" alt="Image" src="https://github.com/user-attachments/assets/6bef97f0-598d-4572-beff-b93798f4d3d6" />

Import the pandas library as pd to read student data from an Excel file called "board2.xlsx". The next line of code calculates the average scores of the students in "Math", "Electronics", "GEAS", and "Communication" for each student and stores it to a new column called "Average". Then, it filters the data to include only "female students" from "Mindanao" with added condition of "Average >= 55". From these filtered results, it displays only the column of "Name", "Track", "Electronics", and "Average" in a new DataFrame called "Mindy". The final output shows the qualified students who meet all the given conditions.


### ECE BOARD EXAM PROBLEM 2:
#### For Track:
<img width="575" height="659" alt="image" src="https://github.com/user-attachments/assets/ee0ac0eb-eac6-45e5-a4a7-833c62f7af74" />

This Python code uses Matplotlib to create a bar graph. The library is imported as plt, and a figure of size 5×5 inches is defined with "plt.figure(figsize=(5,5))". The plt.bar() function is then used to plot a bar graph where the x-axis values come from "Track" which contains the categories Instrumentation, Communication, and Microelectronics, and the y-axis values come from "Average" which hold the average of each students in these three categories. Each bar is colored blue, as specified by additional instruction "color="blue"". The result is a simple bar chart comparing the average values of the three categories under "Tracks".
#### For Gender:
<img width="626" height="652" alt="Image" src="https://github.com/user-attachments/assets/1aa02db0-02dd-47b8-b7ed-a3da710b85d5" />

This code outputs a bar graph using Matplotlib. First, the library is imported as plt. A figure with dimensions 3×5 inches is defined using "plt.figure(figsize=(3,5))". The plt.bar() function is then used to plot bars where the x-axis values come from "Gender" which contains the categories Male and Female, and the y-axis values come from "Average" which represent the average scores for each students in these 2 categories. The bars are colored light green as specified by additional instruction "color="lightgreen"". The resulting chart visually compares the average values between the two categories under "Gender".
#### For Hometown:
<img width="568" height="657" alt="Image" src="https://github.com/user-attachments/assets/16393cc7-3890-4fe3-83f3-72aedb7f99a0" />

This code generates a bar graph using Matplotlib to compare averages based on hometown. The figure size is set to 5×5 inches with "plt.figure(figsize=(5,5))". The plt.bar() function takes values from "Hometown" that contains the categories Luzon, Mindanao, Visayas for the x-axis, and "Average" for the y-axis, which represent the corresponding average scores of each student. The bars are filled with red using the additional instruction "color="Red"". The output is a clear visual comparison of average values among the three categories under "Hometown".
