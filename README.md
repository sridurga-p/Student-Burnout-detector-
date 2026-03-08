# Student Burnout Analyzer
The **Student Burnout Detector** is a simple Python project that analyzes student lifestyle patterns to estimate burnout risk. It focuses on three major factors that commonly affect student mental fatigue: study hours, sleep hours, and mobile usage. By analyzing these factors, the project calculates a burnout score and classifies students into different burnout levels.
The goal of this project is to demonstrate how basic data analysis techniques can be used to identify potential burnout patterns in students. The project uses Python along with common data analysis libraries to process the data and visualize the results.
## Project Idea
Many students experience burnout due to long study hours, insufficient sleep, and excessive mobile phone usage. These habits can negatively affect concentration, productivity, and mental well-being.
This project attempts to simulate a simple burnout detection system by analyzing student activity data and calculating a burnout score. Based on this score, the system categorizes students into different burnout levels.
## Technologies Used
The project is implemented using the following technologies:
* Python for programming
* Pandas for data handling and analysis
* Matplotlib for data visualization
* Jupyter Notebook for development and experimentation

These tools allow quick data manipulation and easy visualization of results.

## Dataset Description
For demonstration purposes, the dataset is manually created inside the notebook. It contains the following attributes for each student:
* Student Name – Identifier for each student
* Study Hours – Number of hours spent studying per day
* Sleep Hours – Number of hours slept per day
* Mobile Hours – Number of hours spent on mobile devices per day

The dataset is converted into a Pandas DataFrame so that it can be easily processed and analyzed.
## Burnout Score Calculation
The burnout score is calculated using a simple formula that considers study hours, mobile usage, and sleep hours.
Burnout Score = (Study Hours × 1.5) + Mobile Hours − Sleep Hours
The logic behind this formula is:
* More study hours increase mental pressure
* Higher mobile usage can increase distraction and fatigue
* More sleep hours reduce burnout

This formula provides a simple way to estimate burnout tendency.
## Burnout Level Classification
After calculating the burnout score, students are categorized into burnout levels using a classification function.
The levels are defined as follows:
Low Burnout – Burnout score less than 5
Moderate Burnout – Burnout score between 5 and 8
High Burnout – Burnout score greater than or equal to 8

This classification helps quickly identify students who may be at risk of burnout.
## Data Visualization
The project also visualizes the burnout scores using a bar chart created with Matplotlib. Each student's burnout score is displayed as a bar, allowing easy comparison between students.
The chart includes:
* Student names on the x-axis
* Burnout scores on the y-axis
* A title indicating the analysis
Visualization makes it easier to interpret the results and identify patterns in the data.
## Project Workflow
The workflow of the project follows these steps:
1. Import required Python libraries
2. Create a dataset containing student activity information
3. Convert the dataset into a Pandas DataFrame
4. Calculate the burnout score using the defined formula
5. Classify students into burnout levels
6. Visualize the burnout scores using a bar chart
This step-by-step process demonstrates how simple data analysis can be performed using Python.
## Conclusion
The results show that students who have higher study hours and mobile usage but lower sleep hours tend to have higher burnout scores. Even though the dataset is small, the project demonstrates how lifestyle factors can influence burnout risk.
This project serves as a basic example of how data analysis can be applied to student wellness and behavior studies.

Future Improvements
This project can be expanded in several ways to make it more realistic and useful:
1. Use a real student dataset instead of manually created data
2. Apply machine learning models to predict burnout levels
3. Add more features such as stress levels, academic workload, and physical activity
4.Build a web or dashboard interface for easier interaction
5.Create a larger visualization system for deeper insights
These improvements would allow the project to evolve from a simple analysis into a more advanced burnout prediction system.
If you want, I can also give you a **more professional GitHub README (with badges, project structure, installation steps, and screenshots)** which will make your repository look **much stronger for recruiters or college submissions.**
