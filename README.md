# Analysis of a Country’s GDP, Population, and Economic Structure
Analysis of data for countries around the world using Python: GDP, GDP per capita, population, and the contributions of the industrial, agricultural, and service sectors. Summaries by country cover the 2016–2023 period.

**Read the full case study explanation on Medium: (https://medium.com/@dickyabrians/big-economy-so-what-interpreting-global-economic-data-2016-2023-e88348075091?sharedUserId=dickyabrians)**

## 📌 Project Background & Objectives

1. Average share of the industrial, agricultural, and service sectors in GDP by continent.
2. 10 countries with the highest average GDP growth.
3. The correlation between population growth and GDP growth.
4. Comparison of average GDP and average GDP per capita (10,000 USD threshold).

## 🗂️ Repository Structure
```text
capstone_project_gdp/
├── README.md
├── requirements.txt
├── data/                  
│   ├── P_Data_Extract_From_World_Development_Indicators.csv
│   ├── Data Benua.csv
│   ├── Total Populasi.csv
│   ├── GDP.csv
│   ├── Agriculture Value Added.csv
│   ├── Industry Value Added.csv
│   └── Service Value Added.csv
├── notebook/
│   ├── business_sector_to_GDP.ipynb
├── assets/
│   ├── P_Data_Extract_From_World_Development_Indicators.csv
│   ├── P_Data_Extract_From_World_Development_Indicators.csv
│   ├── P_Data_Extract_From_World_Development_Indicators.csv
    └── Service Value Added.csv
```

---

## 🗃️ Data and Tools
**Data:**
1. **P_Data_Extract_From_World_Development_Indicators.csv**      (GDP per Capita of each Country (per year))
2. **Data Benua.csv**                                            (Continent and Country Code) 
3. **Total Populasi.csv**                                        (Total Population of each Country)
4. **GDP.csv**                                                   (Gross Domestic Product of each Country)
5. **Agriculture Value Added.csv**                               (Contribution of Agriculture Sector to GDP) 
6. **Industry Value Added.csv**                                  (Contribution of Industry Sector to GDP)
7. **Service Value Added.csv**                                   (Contribution of Service Sector to GDP)

**Data Source: World Bank Open Data*

**Tools:**
Jupyter Notebook (Python)


**Data Cleaning:**

**1. Reading and Organizing the Formatting.**

a. Reading a CSV with an automatically detected separator (sep=None) and a comma as the decimal separator.

b. Removing text within square brackets in column names using regex.

c. Convert the year column to numeric, using errors='coerce' so that non-numeric values ​​become NaN.


**2. Modifying the GDP per Capita Data Structure**

a. Convert from wide format (years as columns) to long format using `melt`.

b. Convert Year to an integer and GDP per Capita to a numeric type.

c. Sort by country and year.

d. Remove rows without GDP per capita, as well as the Series Name and Series Code columns.


**3. Preparing Six Supporting Datasets**

a. Selecting only the required columns.

b. Convert OBS_VALUE to numeric.

c. Standardize column names—for example, change REF_AREA to Country Code.

d. Convert the Year and Total Population types to integer.


**4. Combining and Examining Data**

a. Perform a left merge based on country code and year (continent data is based solely on country code).

b. Comparing the number of rows before and after the merge.

c. Counting empty values, including by country.


**5. Handling Null Values ​​and Filtering**

a. Removing rows without Industry Value Added.

b. Limiting the period to 2016–2023.

c. Remove all rows that still contain null values ​​(dropna()).


## How to Run

```bash
pip install -r requirements.txt
jupyter notebook
```
Open business_sector_to_GDP.ipynb, then select **Restart Kernel** and **Run All**.

## Result
**Comparison of average GDP and average GDP per capita (10,000 USD threshold)**
![Analysis of a Country’s GDP, Population, and Economic Structure](assets/gdp_vs_gdp_per_capita.png)
**The correlation between population growth and GDP growth.**
![Analysis of a Country’s GDP, Population, and Economic Structure](assets/scatter_populasi_gdp.png)
**Average share of the industrial, agricultural, and service sectors in GDP by continent**
![Analysis of a Country’s GDP, Population, and Economic Structure](assets/top_contributor_continent.png)
**10 countries with the highest average GDP growth**
![Analysis of a Country’s GDP, Population, and Economic Structure](assets/top10_gdp_growth.png)

## Key Findings
1. The service sector is the largest contributor on every continent, ranging from approximately 51% (Africa) to 66% (North America).
2. The highest share of agriculture is found in Africa (around 19%), while the lowest is in Europe (around 3.5%). The highest share of industry is found in South America (around 32%) and Asia (around 30%).
3. Highest average GDP growth: Guyana (23.65%), Zimbabwe (17.79%), and Syria (16.70%).
4. Population growth shows almost no correlation with GDP growth (r = 0.06; 184 countries).
5. GDP and GDP per capita show a moderate correlation on a logarithmic scale (r = 0.46). A large economy does not necessarily mean a high GDP per capita.

