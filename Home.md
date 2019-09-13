# Clustering Food Venues in Canadian Cities
This wiki serves as a project outline, for the IBM Applied Data Science Capstone project.

### Contents
1. [Introduction](#introduction)  
1.1 [Background](#background)  
1.2 [Problem](#problem)  
1.3 [Audience](#audience)  
2. [Data](#data)  
2.1 [Foursquare Location Data](#foursquare-location-data)  
2.2 [Example](#example)  
3. [Method](#method)
4. [References](#references) 

## Introduction
### Background
Food venues are one of the most numerous and most diverse businesses in any major City. Following economic recessions, competition among these small businesses is fierce. Information on where different types of food restaurants are aggregated in major Canadian cities may help business owners understand both who their competition is but also where local population demographics may favor certain restaurant types.
### Problem
How do geographic areas within a city and between cities compare, with regard to concentrations of different categories of food businesses?
### Audience
This project is aimed at restauranteurs, realtors, small business owners, or even consumers, who might benefit from more insight into the distribution of different types of food businesses between postal code locations and cities.

## Data
## Canadian Postal Codes
I will examine the three largest Canadian municipalities<sup>[1](#references)</sup>, using postal code lists collected on Wikipedia<sup>[2](#references)</sup>. These tables can be scraped using pandas <code>read_html</code> and reshaped as needed.
### Foursquare Location Data
Foursquare's location dataset is one of the most comprehensive available. Built from 13+ billion crowd-sourced "check-ins" since 2009, the data is used by over 150,000 developers such as Apple, Samsung, Twitter, and Uber.<sup>[3](#references)</sup> Foursquare's data is freely accessible via its Places API. The API's Search endpoint returns up to 50 venues within a radius of a location, including basic venue data such as name, categories, and location.
### Example
Taking Toronto for example, we can call the Foursquare API's Search endpoint to obtain JSON containing the names and categories of three restaurants in Montreal, Quebec. We can then extract the relevant data from the JSON into a <code>DataFrame</code>.  

Place | Place Latitude | Place Longitude | Name | Latitude | Longitude | Category
--- | --- | --- | --- | --- | --- | ---
H0M | 45.6986 | -73.5025 | Tenuta | 45.694548 | -73.509593 | Italian Restaurant
H0M | 45.6986 | -73.5025 | Dairy Queen Store | 45.696467 | -73.492754 | Fast Food Restaurant
H0M | 45.6986 | -73.5025 | Tim Hortons | 45.690808 | -73.496677 | Coffee Shop

Note that the Foursquare geocoder can geocode using just the first three characters of the postal code (forward sortation area, or FSA). It can thus be used to obtain the coordinates of each FSA for further analysis.

## Method
After scraping the FSAs from Wikipedia, I will use them to iteratively query the Foursquare Search endpoint to return 50 venues of the umbrella category 'Food' within 1 km of each postal code. This will result in a dataset of a few thousand venues distributed throughout each city, to represent the characteristics of each postal code area and each city.

I will also use Foursquare's categories hierarchy to further categorize each venue according to broader categories. (E.g. 'Sushi Restaurant' may also be categorized as 'Japanese Restaurant' and 'Asian Restaurant'.)

For analysis, I will use one-hot encoding on the categories, followed by k-means clustering machine learning to cluster the FSAs according to their characteristic food categories. The top categories per FSA, per city and per cluster will then be determined as well as the breakdown of clusters and categories between cities.

## References
1. https://en.wikipedia.org/wiki/List_of_the_100_largest_municipalities_in_Canada_by_population
1. https://en.wikipedia.org/wiki/List_of_postal_codes_of_Canada:_M
1. https://foursquare.com/about  