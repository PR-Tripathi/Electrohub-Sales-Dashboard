# 📊 Electrohub Sales Dashboard

## Purpose

Provide end-to-end sales intelligence by analyzing revenue, profitability, product performance, promotions, customer behavior, and geographic trends through an interactive Power BI dashboard.

## Description

The Electrohub Sales Dashboard is a multi-page Power BI solution that transforms transactional sales data into actionable business insights. It enables users to track key performance metrics, compare periods, identify top and bottom-performing products, analyze promotions, and explore transaction-level details through interactive visualizations and filters.

## Dashboard Pages

### 🏠 Overview

* Net Sales trend analysis
* Profit vs. Net Sales correlation
* Promotion discount analysis
* Geographic sales distribution
* Total Orders KPI

### 🏆 Top / Bottom 5 Analysis

* Top & Bottom 5 Products by:

  * Net Sales
  * Units Sold
  * Profit

### 📅 Sales Comparison

* Compare two custom time periods
* Analyze:

  * Net Sales
  * Profit
  * Units Sold

### 🔄 Interactive Analysis

* Dynamic filtering with date slicers
* Real-time analysis of sales, profit, and quantity metrics

### 📋 Transaction Details

* Detailed sales records with drill-through capability
* Filter by date, customer, product, and promotion

## Data Model

Built using a **Star Schema** consisting of:

* Fact Sales Table
* Customer Dimension
* Product Dimension
* Promotion Dimension
* Dual Date Tables
* Measures Table

## Key Metrics

* Net Sales
* Total Sales
* Profit
* Units Sold
* Discount
* Discount %
* Price Per Unit

## Features

* Multi-page interactive dashboard
* Geographic sales mapping
* Dual-period comparison analysis
* Product ranking insights
* Cross-filtering and drill-through
* Optimized Star Schema model

## Tech Stack

* Microsoft Power BI
* DAX
* Star Schema Data Modeling
* Interactive Charts, Maps, Tables & KPIs

