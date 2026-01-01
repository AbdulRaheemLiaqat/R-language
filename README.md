# R Exploratory Data Analysis & Web Scraping Project

## 📌 Project Objectives
This project demonstrates the use of the R programming language for:
1. Exploring built-in datasets available in R
2. Performing Exploratory Data Analysis (EDA) using summary statistics and visualizations
3. Scraping data from a static website
4. Organizing and documenting an R project using GitHub

---

## 🛠 Tools and Technologies Used
- R Programming Language
- RStudio
- Packages:
  - rvest (for web scraping)
  - dplyr (for data manipulation)
  - tidyverse (for data handling)
  - graphics (base R plotting functions)

## 📊 Part 1: Exploratory Data Analysis (EDA)

### Dataset Used
- **Name:** iris  
- **Source:** Built-in R dataset  
- **Description:** Contains measurements of sepal length, sepal width, petal length, and petal width for three species of iris flowers.

### EDA Performed
- Listing all available built-in datasets using `data()`
- Loading the iris dataset
- Summary statistics using `summary()`
- Visualizations:
  - Histogram for data distribution
  - Boxplot for feature comparison
  - Scatter plot to show relationships between variables

## 🌐 Part 2: Web Scraping

### Website Selected
- **URL:** https://quotes.toscrape.com/
- **Type:** Static website

### Data Scraped
- Quote text
- Author name
- Associated tags

### Libraries Used
- rvest for HTML parsing and data extraction
- dplyr for structuring the scraped data

### Output
- Extracted data stored in a structured data frame
- Displayed using `head()` and `str()`
