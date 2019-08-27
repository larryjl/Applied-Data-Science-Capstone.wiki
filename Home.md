# Battle of the Cities
This wiki serves as a project outline, for the Applied Data Science Capstone project.

### Contents
1. [Introduction](#introduction)  
1.1 [Background](#background)  
1.2 [Problem](#problem)  
1.3 [Audience](#audience)  
2. [Data](#data)  
2.1 [Foursquare Location Data](#foursquare-location-data)  
2.2 [Example](#example)  
3. [References](#references) 

## Introduction
### Background
Vegetarian foods are among the top 10 restaurant trends of 2019<sup>[1](#references),[2](#references)</sup>. Savvy restauranteurs, may want to capitalize on this trend by opening a vegetarian restaurants, but they may face fiercer competition in some cities than others.
### Problem
Which major Canadian city has the fewest restaurants in the city center per capita, and the fewest vegetarian / vegan focused restaurants per capita? Furthermore, how do vegetarian restaurants rate, according to Foursquare users, compared to other restaurants in each city.
### Audience
This project is aimed at prospective restauranteurs who would open a new vegetarian restaurant in Canada.

## Data
## Largest Canadian Municipalities by Population
I will examine the 100 largest Canadian municipalities, provided by [Wikipedia](https://en.wikipedia.org/wiki/List_of_the_100_largest_municipalities_in_Canada_by_population), with data collected from Statistics Canada. This table includes the population as of the most recent census (2016).
### Foursquare Location Data
Foursquare's location dataset is one of the most comprehensive available. Built from 13+ billion crowd-sourced "check-ins" since 2009, the data is used by over 150,000 developers such as Apple, Samsung, Twitter, and Uber.<sup>[3](#references)</sup> Foursquare's data is freely accessible via its Places API. The API's Search endpoint returns up to 50 venues within a radius of a location, including basic venue data such as name, categories, and location. Venue details, such as rating, can also be queried for each venue.
### Example
Taking Toronto for example, we can obtain the id's and categories of 10 restaurants city-wide from Toronto, Ontario using Foursquare's search API.

We can then query the venue details of each restaurant, by venue id, to obtain the rating for further analysis.

## References
1. https://www.foodserviceandhospitality.com/top-10-food-trends-for-2019/  
1. https://restaurant.org/research/reports/foodtrends  
1. https://foursquare.com/about  