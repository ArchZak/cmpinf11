# Technical Design Doc

**Authors: ArchZak, Mohammad Mustafa Arghand, Justin le**\
**Project: CMPINF0011 Final Project**\
**Team Name: The CheeseBurghers**\

We will be working as a team to identify what the best neighborhood in Pittsburgh is by using data-driven methods to back our arguments. Our analysis and other arguments will be carried out in this notebook. 

# Problem

We need to identify the best neighborhood in Pittsburgh, and need to back up our argument with data. However, what makes a neighborhood "good" or "bad" is subjective, so we we need to establish a set of rules to compare neighborhoods. We will accomplish this using publicly available and reproducible datasets. 

## Goals

- Identify a set of metrics(such as crime-rate, rent costs, nearby establishments, etc) that we believe contribute to the quality of a neighborhood
- Find relevant datasets that are easy to understand and universal
- Use techniques and analysis that are transparent and easily reproducible for other people

## Non-Goals

- We will keep the set of metrics small in scope and explain that this is subjective to our opinion, not something that factors everything
- We will base our opinion of a neighborhood based on the analytics we gather and nothing else

# Proposed Solution

We will use three publicly available datasets to evaluate Pittsburgh neighborhoods based on crime, affordability, and neighborhood infrastructure. This also ensures that we have repdroducible queries and calculations. 

## High-level Approach

1) Infrastructure will be used to query for number of complaints and most common issues if at all
2) Median rent and then we will consider information about high and low costs using a ranking or ordering
3) Crime rates per 1000 people, so what crimes and how often they get reported and then can also establish rankings

### Datasets

1) https://data.wprdc.org/dataset/pittsburgh-311-data -> potholes, maintenance
2) https://www.alleghenycounty.us/Services/Health-Department/Community-Indicators-and-Health-Data?hcn=%2Findicators%2Findex%2Fview%3FindicatorId%3D6361%26localeTypeId%3D3%26periodId%3D11479%26 -> monthly rent stats
3) https://data.wprdc.org/dataset/monthly-criminal-activity-dashboard -> criminal stats per 1000
