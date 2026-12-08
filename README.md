<p align="center">
  <img src="assets/UPC.png" alt="Université Paris Cité" height="65">&nbsp;&nbsp;&nbsp;
  <img src="assets/lipade.png" alt="LIPADE" height="65">&nbsp;&nbsp;&nbsp;
  <img src="assets/diNo.png" alt="diNo" height="65">
</p>

# LIPADE Data Science

This course is for students in Master 1.
It covers topics relevant to data analytics for large scale data.
We start by discussing methods and techniques for data pre-processing (data integration, data cleaning, data summarization), and we then present data analysis techniques (frequent itemsets, clustering, classification) and how they have evolved in response to the requirements of large scale and streaming data analytics. Students participate in group projects, and get hands on experience on the subjects presented in the class.

Prerequisites: good knowledge of databases, good programming skills, basic knowledge of probability and statistics. 

## Course topics

1. [Introduction to Python](labs/Lab1_%20IntroductiontoPython/)
2. [Configuring a Spark platform](labs/Lab2_Configuring%20a%20Spark%20platform/)
3. [Spark SQL, DataFrames, and DataSets](labs/Lab3_SparkSQL,%20DataFrames,%20and%20DataSets/)
4. [Obtaining, processing and preparing data with Spark](labs/Lab4_Obtaining,%20processing%20and%20preparing%20data%20with%20Spark/)
5. [Spark Machine Learning Library MLlib](labs/Lab5_Spark%20Machine%20Learning%20Library%20MLlib/)
6. [Association rules (frequent itemsets)](labs/Lab6_Association%20rules%20%28Frequent%20Itemset%29/)
7. [Collaborative filtering](labs/Lab7_Collaborative%20Filtering/)
8. [Clustering](labs/Lab8_Clustering/)
9. [Classification](labs/Lab9_Classification/)
10. [Regression](labs/Lab10_Regression/)

## Course information

- Instructor, TA: Prof. Themis Palpanas, Manos Chatzakis
- Moodle course: [todo](todo)

## Conda setup

Install Conda, then run these commands from the repository root:

```bash
conda env create -f environment.yml
conda activate data-science-lipade
jupyter lab
```

