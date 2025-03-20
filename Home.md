# **Query Squad Project Wiki**

Welcome to the **Query Squad Project Wiki**! This repository contains tools and scripts for scraping, cleaning, and analyzing used car data from [TheAA](https://www.theaa.com) and [Cinch](https://www.cinch.co.uk). The goal is to extract meaningful insights about pricing, mileage, fuel type, transmission, and other attributes of used cars.

This wiki provides comprehensive information about the project, its setup, usage, and contributions.

---

## **Table of Contents**
1. [Overview](#overview)
2. [Features](#features)
3. [Installation](#installation)
4. [Usage](#usage)
5. [Data Extraction Process](#data-extraction-process)
6. [Data Cleaning & Transformation](#data-cleaning--transformation)
7. [Visualizations](#visualizations)
8. [Output Files](#output-files)
9. [Contributing](#contributing)
10. [License](#license)

---

## **Overview**

The **Query Squad Project** is a web scraping and data analysis project designed to extract and analyze used car listings from two popular websites: [TheAA](https://www.theaa.com) and [Cinch](https://www.cinch.co.uk). It uses R programming along with libraries such as `rvest`, `dplyr`, and `ggplot2` to scrape, clean, and visualize data.

### Key Objectives:
- Scrape car details (name, price, year, mileage, fuel type, transmission) from multiple pages.
- Combine and clean the data into a unified dataset.
- Generate insightful visualizations to explore trends in the data.

---

## **Features**

- Scrapes data from **TheAA** and **Cinch** across multiple pages.
- Extracts key attributes such as car name, price, year, mileage, fuel type, and transmission.
- Combines data from both sources into one dataset for analysis.
- Generates visualizations including histograms, scatter plots, box plots, and correlation heatmaps.
- Exports cleaned data and visualizations for further use.

---

## **Installation**

To set up the project locally, follow these steps:

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/your-repo/query-squad-project.git
   cd query-squad-project
   ```

2. **Install Required R Packages**:
   Install the necessary R libraries using the following commands:
   ```R
   install.packages(c("rvest", "httr", "dplyr", "stringr", "ggplot2", "ggcorrplot"))
   ```

3. **Run the Script**:
   Execute the script in your R environment:
   ```R
   source("scrape_and_analyze.R")
   ```

---

## **Usage**

### Running the Script
1. Run the `scrape_and_analyze.R` script to:
   - Scrape data from TheAA and Cinch.
   - Clean and transform the scraped data.
   - Generate visualizations and summary statistics.
2. The cleaned dataset (`scraped_cars_data.csv`) and visualizations will be saved in the working directory.

### Example Workflow
```R
# Load required libraries
library(rvest)
library(httr)
library(dplyr)
library(stringr)
library(ggplot2)
library(ggcorrplot)

# Run the main script
source("scrape_and_analyze.R")
```

---

## **Data Extraction Process**

### **TheAA**
- Scrapes car details such as name, price, year, mileage, fuel type, and transmission.
- Loops through pages 1 to 15 to gather data.

### **Cinch**
- Dynamically determines the total number of pages (up to 13) based on pagination links.
- Extracts similar car details as TheAA.

Each page's data is stored in a list and combined into a single dataset after all pages are processed.

---

## **Data Cleaning & Transformation**

After scraping, the data undergoes the following cleaning steps:
1. Removes unnecessary characters (e.g., "£", ",", " miles").
2. Converts numeric columns (Price, Mileage) to appropriate numeric types.
3. Handles missing or inconsistent data by replacing them with `NA`.
4. Adds a "Source" column to differentiate between TheAA and Cinch data.

The cleaned dataset is then ready for analysis and visualization.

---

## **Visualizations**

The project generates several visualizations to provide insights into the data:

1. **Box Plots**:
   - Compares Price and Mileage distributions across different years.
   - Highlights trends and outliers in pricing and mileage.

2. **Histogram**:
   - Displays the distribution of car prices.
   - Helps identify common price ranges.

3. **Scatter Plot**:
   - Shows the relationship between Mileage and Price.
   - Differentiates data points by source (TheAA vs. Cinch).

4. **Correlation Heatmap**:
   - Visualizes correlations between Price, Mileage, and Year.
   - Provides insights into how these variables interact.

All visualizations are saved as image files (`*.png` or `*.pdf`) in the working directory.

---

## **Output Files**

The project generates the following output files:
1. `scraped_cars_data.csv`: The cleaned and combined dataset containing car details from both TheAA and Cinch.
2. Visualization files:
   - `line_plot_year_price_mileage.png`
   - `car_price_vs_mileage_plot.png`
   - `correlation_heatmap.pdf`

These files can be found in the working directory after running the script.

---

## **Contributing**

We welcome contributions to improve this project! To contribute:
1. Fork the repository.
2. Create a new branch for your feature or bug fix.
3. Submit a pull request with a detailed description of your changes.

Please ensure your code adheres to best practices and includes appropriate documentation.

---

## **License**

This project is licensed under the [MIT License](LICENSE). Feel free to use, modify, and distribute the code as per the terms of the license.

---

For questions or feedback, please contact the project maintainers via GitHub issues or email.

Happy coding! 🚗📊

---

This wiki provides a structured and professional guide to your project. You can copy and paste it directly into your GitHub Wiki section. Let me know if you'd like further adjustments! 😊