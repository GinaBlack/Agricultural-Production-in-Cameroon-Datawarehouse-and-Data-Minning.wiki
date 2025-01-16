**In this section, we are going to talk about the Project Workflow but before that, we will highlight the main technologies used and the python dependencies used in the project**

## Technologies Used

***MySQL Workbench**: To store and manipulate the dataset.
* **VScode or Jupiter Notebook**: Main IDE used to write scripts in the project.
* **Python**: Programming Language (PL) used
* **pip, required python packages and dependencies**

## Packages and Dependencies
* Scikit-learn
* Matplotib
* Pandas
* Seaborn
* Scipy
* SQLite3
* Fuzzywuzzy
* Mysql-connector
* Mysql-connector for python


# Project Workflow

### Data Collection
* Demographic data related to Cameroon's Agricultural system was scraped from sites over the internet like Wikipedia, World Wide Fund (WWF), Food and Agriculture Organization, International Trade Administration and stored into different csv files.

### ETL (Extract, Tranform and Load)
* The dataset was cleaned (with the use of python scripts) and loaded into the database(cameroon_agric) in MySQL Workbench.

### Data warehouse Schema design
* The schema (or ERD) was gotten by performing a reverse engineering process on the dataset in MySQL Workbench.

### OLAP (Online Analytical Processing) Queries
Some of the OLAP quries performed include;
1. Growing Rate.
2. Monthly Production
3. Production Trends
4. Average Yield
5. Crop Performance 

### Model Implementation and Evaluation
The following steps were undertaken to implement and evaluate the model's performance
1. Load the merged feature data (merged_df) to the script
2. Initial data exploration
3. Handling of missing data
4. Preprocess(filter) the Region_Name column from the region_dim csv file.
5. Merge and use fuzzy match to match regions to the merged_df.
6. Encodes categorical data (non-numeric data)
7. Relevant feature selection 
8. Standardize and  Scale selected features to have unit variance (uniform variation)
9. Apply PCA for dimension reduction. PCA reduced the dimension of the dataset while retaining 95% of the variance
10. Cluster validation. Metrics such as Silhoutte_Score, Davies_Bouldine Index, Calinski-Harabasz Index were used to calculate the optimal number of clusters.
11.Optimal Number of clusters used for clustering.
12. Use t-SNE to visualize the clusters on a two dimensional figure
13. Save cluster results in a csv file.

**Note**: Silhoutte_Score, Davies_Bouldine Index, Calinski-Harabasz Index were used to evaluate the model's performance.

### Model Result Intepretation

Annual_Rainfall: Represents the annual rainfall for each region in a given year (measured in mm).
Year: The year in which the data was recorded.
Total_Annual_Production: The total agricultural production for the year, which could be measured in tons or another unit.
Avg_Temperature: The average temperature for the region in the given year (measured in °C).
Moisture_Index: Represents the moisture content in the region, which could influence crop growth (measured in some index units).
Production_Variability: A measure of the variability in production over time, indicating how consistent or erratic the production is across years.
Region_ID_10 to Region_ID_9: These columns indicate binary flags (0 or 1) for various regions. The "1" value indicates the region’s presence or relevance in that specific column, possibly in relation to the broader region's categorization.
Cluster: This is the cluster label assigned to the region based on the k-means clustering. The cluster number categorizes the regions based on their agricultural characteristics and other variables. There are two main clusters in this dataset:
Cluster 2: Low Capacity (regions with lower agricultural capacity or production potential).
Cluster 1: Moderate Capacity (regions with moderate agricultural capacity or production potential).
Cluster_Label: A textual label describing the cluster. It categorizes regions as either "Low Capacity" (Cluster 2) or "Moderate Capacity" (Cluster 1).
Region_ID: A unique identifier for each region, which appears to be a concatenated string of values representing various region IDs.
Region_Name: The name of the region.
Key Observations from the Data:
Clusters: The data has two clusters:

Cluster 2 (Low Capacity): Regions such as Southwest, Littoral, South, East.
Cluster 1 (Moderate Capacity): Regions such as North, West, Centre, Farnorth, Adamawa, Northwest.
Annual Trends:

The Annual Rainfall remains relatively stable across the years, with values around 1750 mm for most of the years. However, North shows a higher value of 1833.3333 mm in 2022.
Production fluctuates yearly, with some regions experiencing higher total annual production (e.g., Southwest in 2019 with 5375.56 units) compared to others (e.g., East in 2022 with 4788.83 units).
Temperature & Moisture: The Average Temperature is fairly constant around 21.3°C for the first few years but increases slightly for regions in the Moderate Capacity cluster (e.g., Farnorth and Adamawa with 26.47°C in 2021).

### Recommendations
Based on the results obtained, here are the crops that adapt well to each cluster (Low Agricultural Production capacity clusters and High Agricultural Production capacity clusters)

**a. Low Capacity Clusters (2)**
Low Water Requirement Crops (Best for Low Capacity Clusters):
These crops are more resilient to water stress and are ideal for areas with limited water supply. Examples include:

Maize
Sweet potato
Chilli
Cowpea
Sorghum
Millet
Rubber
Carrot
Mango
Eggplant
Avocado
Orange
Papaya
Sugar cane
Mushroom

**b. Moderate Capacity Clusters
Moderate Water Requirement Crops (Best for Moderate Capacity Clusters):
These crops require a balanced amount of water, ideal for regions with moderate water availability. Examples include:**

Macabo
Taro
Cassava
Onion
Garlic
Watermelon
Potato
Paddy rice
Soya
Tomatoes
Voandzou
Cocoa
Robusta coffee
Coffee Arabica
Cabbage
Pepper
Black nightshade# 

 


