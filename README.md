# Analysis of a Country’s GDP, Population, and Economic Structure
Analysis of data for countries around the world using Python: GDP, GDP per capita, population, and the contributions of the industrial, agricultural, and service sectors. Summaries by country cover the 2016–2023 period.

**Read the full case study explanation on Medium: (...)**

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
1. P_Data_Extract_From_World_Development_Indicators.csv      #GDP per Capita of each Country (per year)
2. Data Benua.csv                                            #Continent and Country Code 
3. Total Populasi.csv                                        #Total Population of each Country
4. GDP.csv                                                   #Gross Domestic Product of each Country
5. Agriculture Value Added.csv                               #Contribution of Agriculture Sector to GDP 
6. Industry Value Added.csv                                  #Contribution of Industry Sector to GDP
7. Service Value Added.csv                                   #Contribution of Service Sector to GDP
**Data Source: World Bank Open Data*

**Tools:**
Jupyter Notebook (Python)

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook
```
Open business_sector_to_GDP.ipynb, then select **Restart Kernel** and **Run All**.

## Result
**Comparison of average GDP and average GDP per capita (10,000 USD threshold)**
![Analysis of a Country’s GDP, Population, and Economic Structure](dashboard/gdp_vs_gdp_per_capita.png)
**The correlation between population growth and GDP growth.**
![Analysis of a Country’s GDP, Population, and Economic Structure](dashboard/scatter_populasi_gdp.png)
**Average share of the industrial, agricultural, and service sectors in GDP by continent**
![Analysis of a Country’s GDP, Population, and Economic Structure](dashboard/top_contributor_continent.png)
**10 countries with the highest average GDP growth**
![Analysis of a Country’s GDP, Population, and Economic Structure](dashboard/top10_gdp_growth.png)

## Key Findings
1. The service sector is the largest contributor on every continent, ranging from approximately 51% (Africa) to 66% (North America).
2. The highest share of agriculture is found in Africa (around 19%), while the lowest is in Europe (around 3.5%). The highest share of industry is found in South America (around 32%) and Asia (around 30%).
3. Highest average GDP growth: Guyana (23.65%), Zimbabwe (17.79%), and Syria (16.70%).
4. Population growth shows almost no correlation with GDP growth (r = 0.06; 184 countries).
5. GDP and GDP per capita show a moderate correlation on a logarithmic scale (r = 0.46). A large economy does not necessarily mean a high GDP per capita.

