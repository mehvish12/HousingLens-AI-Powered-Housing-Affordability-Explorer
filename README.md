# HousingLens – AI-Powered Housing Affordability Explorer

**Final project for the Building AI course**

## Summary

HousingLens uses data analytics and machine learning to explore housing affordability. It analyzes rent, home prices, and household income to identify areas where housing costs may be difficult to afford and help communities make informed decisions.

## Background

Housing affordability is an important problem affecting individuals, families, and communities. In many cities, rent and home prices increase while household incomes do not always grow at the same rate.

People looking for housing often struggle to understand which areas are affordable based on their income. Nonprofit organizations and policymakers also need reliable information to understand housing challenges and identify communities that may need support.

The motivation behind this project is to use artificial intelligence and data analytics to make housing information easier to understand and more accessible.

The project aims to address the following problems:

- Increasing rental and housing costs.
- Differences between household income and housing expenses.
- Difficulty comparing affordability across different locations.
- Limited access to understandable housing market insights.
- Difficulty identifying areas experiencing worsening affordability.

## How is it used?

HousingLens is designed as a data-driven dashboard that allows users to explore housing affordability across different cities and neighborhoods, depending on available data.

The proposed process:

1. Users select a city, county, or geographic area.
2. The system collects and analyzes available housing and income data.
3. Machine learning models examine historical patterns and estimate possible future trends.
4. The dashboard displays housing prices, rental costs, income comparisons, and affordability indicators.
5. Users explore visualizations to understand differences between locations.

**Potential users:**

- Individuals and families searching for affordable housing.
- Nonprofit organizations working on housing affordability.
- Researchers studying housing market trends.
- Local government organizations and policymakers.

## Data sources and AI methods

### Data sources

The project will use publicly available datasets, including:

- **U.S. Census Bureau – American Community Survey (ACS):** Household income, housing costs, and demographic information.
  https://www.census.gov/programs-surveys/acs/data/data-via-api.html

- **Zillow Research Housing Data:** Historical home values, rental prices, and housing market trends.
  https://www.zillow.com/research/data/

These datasets will be evaluated for geographic coverage, completeness, compatibility, and update frequency before analysis.

### AI techniques

The project will explore the following methods:

**1. Linear Regression**

Used to examine relationships between household income, rental costs, and housing prices.

**2. Predictive Modeling**

Used to explore historical housing trends and estimate potential future changes in rental prices and housing costs.

**3. Classification**

Used to group locations into affordability categories based on housing expenses relative to household income.

**4. Data Visualization**

Used to communicate findings through charts, comparisons, and geographic visualizations.

**5. Model Evaluation**

Training and testing datasets will be separated to evaluate how well the models perform on unseen data and reduce the risk of overfitting.

## Challenges

The project has several limitations and challenges:

- Public datasets may contain missing, outdated, or inconsistent information.
- Housing prices and income levels can change over time.
- Different neighborhoods may have different housing market conditions.
- Machine learning predictions are estimates and cannot guarantee future housing prices.
- Demographic data must be handled responsibly to avoid unfair assumptions or discrimination.
- Data privacy and responsible use of information must be considered.

The system will provide general housing market insights rather than personalized financial or housing advice.

## What next?

Future improvements could include:

- Developing an interactive dashboard with maps and filters.
- Expanding the analysis to more cities and geographic areas.
- Incorporating additional public housing datasets.
- Improving predictive models with more historical data.
- Comparing rental affordability and homeownership affordability.
- Adding automated reports for nonprofit organizations.
- Exploring ways to help policymakers identify communities that may need housing assistance.

The long-term goal is to develop HousingLens into a useful tool that makes housing data easier to understand and supports better-informed community decisions.

## Acknowledgments

- Elements of AI – Building AI course, University of Helsinki and Reaktor.
- U.S. Census Bureau – American Community Survey.
- Zillow Research – Public housing and real estate datasets.
- Open-source Python libraries and tools may be used in future development, with appropriate attribution and license compliance.

This project is an independent educational project created as part of the Building AI course.
