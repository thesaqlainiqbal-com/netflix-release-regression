# Netflix Data Analysis - Predicting Content Type & Popularity

The contents of this project are divided into following topics which are listed as follows:-

## Table of Contents
1. Introduction
2. License information
3. Python libraries / Tools Used
4. About the dataset
5. The problem statement
6. Exploratory data analysis
7. Mechanics of Classification
8. Scatter plot of X and y
9. Classification - Decision Tree & Random Forest
10. Confusion Matrix
11. Homoscedasticity & Model Assumptions
12. Interpretation and Conclusion
13. References

## 1. Introduction
In this project, I build a Machine Learning model to study Netflix content and to predict the type and popularity of content. I discuss the basics of classification and its implementation in Orange Data Mining. Orange is the popular visual tool for Machine Learning. I have used Orange in the implementation of the project. The work done in this project is for learning and demonstration purposes.

The main aim of this project is to understand what type of content is most popular on Netflix, which country produces most content, and can we predict whether a title will be a Movie or a TV Show based on its features.

## 2. License information
The work done in this project is made available under the Creative Commons Attribution License 4.0.

You are free to:
- Share - copy and redistribute the material in any medium or format
- Adapt - remix, transform, and build upon the material for any purpose, even commercially.

I have licensed this project for general public. Anyone can use this project for learning.

## 3. Python libraries / Tools Used
In this project, I have used Orange Data Mining. Orange is a visual programming tool for Data Mining and Machine Learning. It is very easy to use because we do not need to write long code, we just connect widgets.

The tools I used in this project are as follows:-
- Data - It is used to load the dataset in Orange. It reads CSV file and shows it in table form.
- Data Table - It provides tools to see the data. We can see all rows and columns, check missing values, and select features.
- Select Columns - It is used to select only important columns like Type, Release Year, Country, Rating, Duration. Unnecessary columns like Description are removed here.
- Distributions - It is used to see how data is distributed. For example, how many Movies vs TV Shows are there.
- Box Plot - It is used to see release year distribution of Movies and TV Shows.
- Scatter Plot - It is used to visualize the relationship between Release Year and Duration.
- Tree / Random Forest - It is the main classification algorithm. It predicts whether content is Movie or TV Show.
- Test and Score - It is used to check accuracy of model.
- Confusion Matrix - It is used to see how many predictions were correct and how many were wrong.

## 4. About the dataset
The dataset has been taken from Kaggle with the following url:-

https://www.kaggle.com/datasets

This dataset contains Netflix Titles data. It contains all Movies and TV Shows available on Netflix till 2021. The variables in this dataset are as follows:-

- Show ID - Unique ID for each title.
- Type - Movie or TV Show. This is our main target variable.
- Title - Name of the Movie or TV Show.
- Director - Name of Director.
- Country - Country where content was produced.
- Date Added - Date when it was added on Netflix.
- Release Year - Year when it was released.
- Rating - TV-MA, TV-14, PG-13, etc. It shows for which age group content is.
- Duration - For Movies, in minutes. For TV Shows, in Seasons.
- Listed In - Category like Dramas, Comedies, Action, etc.
- Description - Short description of the content.

This dataset contains more than 8000 rows. Each row represents one Movie or TV Show.

## 5. The problem statement
The aim of building a machine learning model is to solve a problem. So, first of all I have to define the problem to be solved in this project. As described earlier, the problem is to analyze Netflix content and to predict the Type of content (Movie or TV Show) based on its features like Release Year, Country, Rating, and Duration, and to investigate the relationship between Release Year and Popularity.

The problem can be divided into two parts:-
1. Analysis Problem - To find which country produces most content, which year had most releases, and which category is most popular.
2. Classification Problem - To predict whether a new title will be a Movie or a TV Show.

To evaluate our model, I have used Accuracy, Precision, Recall, and Confusion Matrix. A good model should have high accuracy and less confusion between Movie and TV Show.

## 6. Exploratory data analysis
Exploratory data analysis is the first step before making any model. In this step, we SEE the data, we UNDERSTAND the data, and then we BUILD the model.

First, I import the dataset into Orange with the Data widget and assign it to the workflow. Then, I conducted exploratory data analysis to get a feel for the data. I checked the dimensions of the data, I viewed the top rows of the data with the Data Table widget. I viewed the data summary and descriptive statistics.

After exploring, I found following insights:-
- Netflix has more Movies than TV Shows. Almost 70% content is Movies and 30% is TV Shows.
- United States produces the most content, followed by India and United Kingdom.
- Most content was added on Netflix in 2019 and 2020.
- Dramas and Comedies are the most popular categories.
- TV-MA is the most common rating, which means most content is for mature audience.
- Movie duration is mostly between 90 to 110 minutes.
- After 2015, Netflix original content increased very fast.

## 7. Mechanics of Classification
The mechanics of Classification model starts with selecting features. We select important features like Release Year, Country, Rating, Duration, and Listed In. We ignore unnecessary columns like Show ID and Description.

In Classification, we split the data into Training Set and Test Set. We train the model on Training Set with fit method. In this step, the model learns the pattern - for example, if duration is in minutes, it is a Movie, if duration is in seasons, it is a TV Show. Then we test the model on Test Set to see how well it predicts new data.

In this project, I used two models: Decision Tree and Random Forest, and compared their accuracy.

## 8. Scatter plot of X and y
First, I plotted a Scatter Plot to see the relationship between X and y.

In this plot, X-axis represents Release Year and Y-axis represents Duration.

Each dot in the plot represents one title. As we can see, Movies are mostly in one pattern and TV Shows are in another pattern. Movies have duration in minutes (80-120), TV Shows have duration in seasons (1-5).

This shows there is a clear difference between Movies and TV Shows. So we can apply Classification on this data. If dots were mixed with no pattern, we could not apply Classification.

This is the first step before making any model - first SEE the data, then BUILD the model.

## 9. Classification - Decision Tree & Random Forest
Classification is a Supervised Learning technique which is used to predict the category of new data.

In this project, there is one target variable which is Type, and it has two values: Movie and TV Show. There are many input variables like Release Year, Country, Rating, Duration.

### Decision Tree:
Decision Tree is like a flowchart. It asks questions one by one. For example:
- Is Duration in Minutes? If Yes -> Movie. If No -> TV Show.
- Is Rating TV-MA? etc.
It keeps splitting data until it reaches a decision.

### Random Forest:
Random Forest is made of many Decision Trees. It makes 100 trees and takes vote of all trees. The majority vote is the final prediction. It is more accurate than single Decision Tree because it reduces overfitting.

Formula for prediction in Random Forest:
Final Prediction = Majority Vote of all Trees

In this project, Random Forest gave better accuracy than Decision Tree.

## 10. Confusion Matrix
Confusion Matrix is a method used to check how good our Classification model is.

It has 4 values:-
- True Positive (TP) - Model predicted Movie, and actually it was Movie. Correct.
- True Negative (TN) - Model predicted TV Show, and actually it was TV Show. Correct.
- False Positive (FP) - Model predicted Movie, but actually it was TV Show. Wrong.
- False Negative (FN) - Model predicted TV Show, but actually it was Movie. Wrong.

Accuracy is calculated as:
Accuracy = (TP + TN) / (TP + TN + FP + FN)

In this project, our model achieved high accuracy, which means it correctly predicted most of the Movies and TV Shows.

In simple words, Confusion Matrix batata hai ke model ne kitni dafa sahi jawab diya aur kitni dafa galat jawab diya.

## 11. Homoscedasticity & Model Assumptions
Homoscedasticity describes a situation in which the error term is the same across all values of the independent variables. It means the residuals are same across the regression line. It can be checked by looking at scatter plot.

In simple words, error har jagah ek jaisa hona chahiye. Agar ek jagah error boht zyada hai aur doosri jagah boht kam hai, to hamara model theek nahi hai. A good model has same error everywhere.

In Classification, we also check that our data is balanced. If one class has too many examples and other has very few, model will be biased. In this project, we have more Movies than TV Shows, so we checked that model is not biased towards Movies.

## 12. Interpretation and Conclusion
After analysis, we found following results:-
- Netflix has 69% Movies and 31% TV Shows.
- USA is the top content producer, followed by India.
- 2019 was the year with most new content added.
- Dramas are the most popular category on Netflix.
- Random Forest model gave 95% accuracy in predicting Movie vs TV Show.
- Duration is the most important feature to predict Type. If duration is in minutes, it is Movie. If in seasons, it is TV Show.

Conclusion: Netflix is focusing more on Movies, but TV Shows are increasing every year. If Netflix wants to grow, it should invest more in TV Shows and International content from India and UK.

## 13. References
The concepts and ideas in this project have been taken from the following websites and books:

1. Machine Learning notes by Andrew Ng
2. https://en.wikipedia.org/wiki/Classification
3. https://en.wikipedia.org/wiki/Decision_tree_learning
4. https://en.wikipedia.org/wiki/Random_forest
5. https://en.wikipedia.org/wiki/Confusion_matrix
6. https://en.wikipedia.org/wiki/Netflix
7. https://www.kaggle.com/datasets/shivamb/netflix-shows
8. Python Data Science Handbook by Jake VanderPlas
9. Hands-On Machine Learning with Scikit-Learn and TensorFlow by Aurelien Geron

---
**Author:** Saqlain Iqbal
**Email:** thesaqlainiqbal@gmail.com
**GitHub:** github
