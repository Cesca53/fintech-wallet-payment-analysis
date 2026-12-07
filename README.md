# Fintech Wallet & Payment Analysis

## Project Overview

This project evaluates from Jan-Dec 2025 how customer transactions move in and out of the channels, how successful payments are and how the business performs financially throughout the year.
> **Dataset note:** The dataset used in this project was sourced online for analytical practice. The findings demonstrate the analytical approach and should not be interpreted as evidence about a real fintech business.

## Problem Statement

The business processes wallet transactions but lacks a clear understanding of customer payment behaviour, transaction outcomes, and how different payment methods contribute to its overall transaction activity.

## Project Objectives

- Evaluate overall wallet transaction activity and outcomes.
- Analyz e customer transaction behaviour and payment preferences.
- Compare transaction activity across payment methods and channels.
- Examine state-based transaction patterns.
- Identify transaction trends.

## Business Questions

1. What is the total number and value of wallet transactions?
2. What proportion of transactions are successful, failed, or pending?
3. Which customer segments contribute the most transaction activity?
4. Which payment methods and channels are most frequently used?
5. How does transaction activity vary over time?

## Tools Used

- **Power BI Desktop** – Data modelling, DAX calculations, and dashboard development.
- **Power Query** – Data cleaning and preparation.
- **Artificial Intelligence**

## Data Model

The project uses a Star Schema data model, with `FactTransactions` as the central fact table connected to dimension tables for customers, merchants, payment methods, locations, transaction status, and dates.

![Fintech Data Model](Images/Fintech-data-model.jpg)

## Analysis Process

 Firstly, i imported the fintech dataset into Power BI then used Power Query to clean and transform the data. Next i built a Star Schema data model and developed   DAX measures for key performance indicators and analysis. Then i created interactive dashboards to explore transaction activities and business insights.

## Project Files

[View Interactive Dashboard](https://app.powerbi.com/links/HA9LC_WilE?ctid=93665869-adf5-441d-be08-79d9da3810ff&pbi_source=linkShare)
