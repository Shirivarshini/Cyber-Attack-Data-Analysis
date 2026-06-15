# Cyber Attack Data Analysis

## Project Overview

This project performs Exploratory Data Analysis (EDA) on a Cyber Attack Dataset using Python and Pandas. The objective is to understand the dataset, perform basic data cleaning, generate summary statistics, visualize important patterns, and derive meaningful insights.

## Objectives

* Load the dataset using Pandas
* Perform basic data cleaning
* Display summary statistics
* Create data visualizations
* Extract insights from the data
* Document the analysis in a Jupyter Notebook

## Dataset Information

The dataset contains information related to network traffic and cyber attacks with the following features:

* duration
* src_bytes
* dst_bytes
* packet_count
* protocol
* failed_logins
* attack_type

## Technologies Used

* Python
* Pandas
* Matplotlib
* Seaborn
* Jupyter Notebook
* VS Code

## Data Cleaning Performed

* Checked for missing values
* Checked for duplicate records
* Removed duplicate records (if present)
* Verified data types

## Summary Statistics

Descriptive statistics were generated using Pandas to understand:

* Count
* Mean
* Standard Deviation
* Minimum Value
* Maximum Value
* Quartiles

## Visualizations

The project includes the following visualizations:

1. Attack Type Distribution
2. Protocol Distribution
3. Duration Distribution
4. Packet Count vs Source Bytes (Scatter Plot)

## Key Insights

* The dataset contains multiple attack categories such as DDoS, PortScan, BruteForce, and Normal traffic.
* Attack categories are fairly balanced in terms of record count.
* TCP and UDP protocols appear in nearly equal proportions.
* Most network connections have relatively short durations.
* Network traffic characteristics vary significantly across different records.

## Conclusion

This project demonstrates the fundamentals of Exploratory Data Analysis (EDA) using Python. The analysis provides valuable insights into cyber attack patterns and serves as a foundation for future machine learning and cybersecurity applications.

## Author

Shirivarshini A
