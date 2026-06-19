# Edmonton Real Estate Growth Analysis

## Project Overview

This project was developed as part of a Data Analytics Capstone at the Northern Alberta Institute of Technology (NAIT). The objective was to analyze historical residential real estate data in Edmonton to identify neighbourhoods with strong long-term growth potential, stable market performance, and favorable investment opportunities.

The analysis combines historical sold property data with spatial and economic indicators to better understand how property values change over time across Edmonton communities. By integrating external datasets such as the New Housing Price Index (NHPI), Edmonton neighbourhood centroid data, and LRT station locations, the project provides a data-driven framework for evaluating neighbourhood growth patterns.

The final goal of the project was to classify Edmonton neighbourhoods into growth categories and support investment decisions using machine learning models and engineered spatial features.

---

## Project Objectives

The project was designed to answer the following research questions:

1. Can Edmonton neighbourhoods be classified into high, medium, and low growth categories based on historical property value trends?
2. Which neighbourhoods show stable long-term growth instead of high price volatility?
3. Which Edmonton neighbourhoods have experienced the highest historical property value growth?

These questions were explored using historical property sales data, inflation-adjusted pricing, geospatial analysis, and machine learning classification models.

---

## Dataset Description

The main dataset was created by combining residential active listings and historical sold property records. After merging, only sold properties located within Edmonton city limits were retained for analysis.

Additional datasets were incorporated to enrich the analysis:

- **Parcel Addresses Dataset** was used to fill missing community values.
- **New Housing Price Index (NHPI)** from Statistics Canada was used to adjust historical prices for inflation.
- **City of Edmonton Neighbourhood Centroid Dataset** was used to validate geocoded property locations.
- **City of Edmonton LRT Stations and Stops Dataset** was used to calculate the distance between properties and the nearest LRT station.

The final dataset contains property details such as:

- Property class
- Community
- List price
- Sold price
- Sold date
- Floor area
- Year built
- Days on market
- Latitude and longitude
- Inflation-adjusted sold price
- Distance to nearest LRT station

These variables support both spatial analysis and predictive modeling.

---

## Feature Engineering

Several analytical features were created to improve the predictive capability of the dataset:

- **Sold Price Today**  
  Historical sold prices were adjusted using NHPI to estimate present-day value.

- **Price Per SQFT Today**  
  Inflation-adjusted price per square foot was calculated for standard comparison across years.

- **Distance to LRT**  
  The geographic distance from each property to the nearest Edmonton LRT station was calculated in kilometers.

- **Goecoding (Geocoding_notebook.ipynb)**  
  We used Geopy library with Nominatim API to generate latitude and longitude of each property using their addresses. 

- **LRT Access Category**  
  Properties were categorized as Near, Medium, or Far based on LRT distance.

- **Growth Rate**  
  Historical annual growth rates were calculated at the neighbourhood level.

- **Growth Category**  
  Communities were classified into High, Medium, or Low growth categories.

These engineered features helped link market performance, location accessibility, and long-term investment potential.

---

## Group2_MachineLearningModeling (Group2_MLModel.ipynb)

A classification approach was used to predict neighbourhood growth categories.

Two machine learning models were developed and compared:

- **Logistic Regression**
- **Random Forest Classifier**

The target variable was the engineered **Growth Category**, representing neighbourhood growth levels.

The modeling workflow included:

1. Data preparation and cleaning
2. Feature encoding
3. Train-test split
4. Model training
5. Performance evaluation
6. Prediction output generation

The **Logistic Regression** produced the strongest overall performance and was selected as the final model because it better captured the nonlinear relationships between neighbourhood growth, property characteristics, and location-based features.

The final model outputs include predicted neighbourhood growth categories, which support downstream analytical insights.

---

## Tools and Technologies

This project was developed using:

- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Geopy  
- Matplotlib  
- Seaborn  

These tools were used for data cleaning, geocoding, feature engineering, machine learning, and analysis.

---

## How to Run the Project

### Clone this repository
git clone https://github.com/DATA3960/1252_ProjectGroup_2.git

### Install the required Python libraries

```bash
pip install pandas numpy scikit-learn geopy matplotlib seaborn