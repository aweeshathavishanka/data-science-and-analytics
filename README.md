# 📊 Exploratory Data Analysis (EDA) of a Movie Dataset

This project is a practical application of Exploratory Data Analysis (EDA) techniques on a movie dataset. The goal is to uncover initial patterns, test assumptions, and discover insights into what factors contribute to a movie's success. This analysis serves as a hands-on implementation of the concepts from the **Data Science and Analytics (IT3080)** module.

## 🔍 What is Exploratory Data Analysis (EDA)?

Exploratory Data Analysis is a critical initial step in the data analysis process. Instead of formal hypothesis testing, EDA is about getting familiar with the data and summarizing its main characteristics, often with visual methods.

> The primary goals of EDA are to:
>
>   * Discover patterns and relationships between variables.
>   * Spot anomalies, errors, and outliers.
>   * Generate hypotheses that can be tested later.
>   * Check underlying assumptions before formal modeling.

This project walks through a complete EDA workflow, from initial statistical summaries to advanced visualizations.

-----

## 📈 The EDA Workflow: A Step-by-Step Analysis

The Jupyter Notebook in this repository follows a structured approach to exploring the `movie_dataset.csv`.

### **Step 1: Setup and Descriptive Statistics**

**Theory:** The first step in any analysis is to get a quantitative summary of the data. **Descriptive statistics** provide a high-level overview of the central tendency (mean, median), dispersion (standard deviation), and shape of the dataset's distribution.

**Implementation:**

  * The dataset is loaded into a pandas DataFrame.
  * `.info()` is used to check data types and look for missing values.
  * `.describe()` is called to generate a statistical summary for all numeric columns, giving us our first look at variables like `budget`, `revenue`, and `rating`.

-----

### **Step 2: Univariate Analysis (Analyzing Single Variables)**

**Theory:** **Univariate analysis** involves looking at one variable at a time to understand its distribution and characteristics. This is often done visually.

**Implementation:**

  * **Histogram**: A histogram of the `rating` column is created using `seaborn.histplot`. This helps us see the frequency distribution of movie ratings—are most movies rated highly, poorly, or is it a normal distribution?
  * **Box Plot**: A box plot of the `revenue` column is generated using `seaborn.boxplot`. This plot is excellent for visualizing the five-number summary (minimum, Q1, median, Q3, maximum) and quickly identifying potential outliers (e.g., blockbuster movies with exceptionally high revenue).

-----

### **Step 3: Bivariate Analysis (Exploring Relationships)**

**Theory:** **Bivariate analysis** explores the relationship between two variables. This is where we start to uncover connections and potential correlations.

**Implementation:**

  * **Scatter Plot**: A scatter plot (`seaborn.scatterplot`) is used to visualize the relationship between `budget` and `revenue`. Each point on the plot represents a movie, helping us see if higher budgets tend to correspond with higher revenues.
  * **Regression Plot**: To better quantify the trend seen in the scatter plot, a regression plot (`seaborn.regplot`) is used. This overlays a linear regression line on the data points, providing a clearer visual of the strength and direction of the relationship.

-----

### **Step 4: Correlation Analysis**

**Theory:** While visuals are insightful, we can quantify the linear relationship between numerical variables using **correlation**. The correlation coefficient ranges from -1 (perfect negative relationship) to +1 (perfect positive relationship), with 0 indicating no linear relationship.

**Implementation:**

  * **Correlation Matrix**: The `.corr()` method is used to compute the pairwise correlation of the key numerical columns (`budget`, `revenue`, `runtime`, `rating`).
  * **Heatmap**: The resulting correlation matrix is visualized as a **heatmap** using `seaborn.heatmap`. This provides a color-coded grid that makes it easy to spot strong and weak relationships at a glance. The `annot=True` parameter is used to display the correlation coefficients on the plot.

-----

### **Step 5: Data Aggregation (Analysis by Category)**

**Theory:** To derive insights from categorical data, we can use **data aggregation**. This involves grouping the data based on categories and applying a function (like mean, sum, or count) to each group. The `.groupby()` method in pandas is the primary tool for this.

**Implementation:**

  * The `movies_df` is grouped by the `genres` column.
  * The average (mean) `revenue` is calculated for each genre.
  * The results are sorted to identify the top 10 most profitable genres on average, providing valuable insight into which types of movies are most financially successful.

-----

## 🚀 Technologies Used

  * **Language**: Python
  * **Libraries**:
      * `pandas` for data manipulation.
      * `seaborn` & `matplotlib` for advanced statistical visualization.
  * **Environment**: Jupyter Notebook

## 🛠️ How to Run This Project

1.  **Clone the repository:**
    ```bash
    git clone <your-repository-url>
    ```
2.  **Navigate to the project directory:**
    ```bash
    cd <your-project-directory>
    ```
3.  **Install the required libraries:**
    ```bash
    pip install pandas seaborn matplotlib
    ```
4.  **Run the Jupyter Notebook:**
    Launch Jupyter Notebook and open the `.ipynb` file to see the full analysis. Ensure the `movie_dataset.csv` is in the same directory.
