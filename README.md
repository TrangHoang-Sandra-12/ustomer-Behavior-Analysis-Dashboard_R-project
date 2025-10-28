🛒 Customer Behavior Analysis

Author: Trang Hoang   
Made with R, Shiny, and Advanced Data Mining Techniques  
Demo: https://tranghoang2412.shinyapps.io/CustomerBehavior_with_Association_rules/?fbclid=IwY2xjawKpNcpleHRuA2FlbQIxMAABHmdhrKLSl47GIz1QCrhdgJZhhLekUCOGOgGDEiIrT8WAEO-P6lgkjoa0ZFRS_aem_hHExiiQoQHO9AEfCJ32pzA

📘 Overview

This project develops a Customer Behavior Analysis System that applies association rule mining to uncover hidden relationships and behavioral patterns in customer data. By integrating data preprocessing, rule discovery, and interactive visualization, the system enables businesses to identify purchasing trends and design personalized marketing strategies.

The project is implemented entirely in R, combining data mining, object-oriented programming (R6), and Shiny dashboard development for an end-to-end analytical pipeline.

🎯 Objectives

Analyze customer data to uncover association patterns between behaviors, preferences, and demographics.

Support both automatic (CAIM) and manual binning for flexible data discretization.

Generate association rules and class association rules (CARs) for behavior-based segmentation.

Provide an interactive Shiny dashboard for real-time exploration and visualization.

⚙️ Methodology
🔹 Data Preprocessing

Validate data integrity and structure with a custom check_data() function.

Handle missing values dynamically (mean/mode imputation).

Convert categorical variables to factors and remove irrelevant or highly incomplete columns.

🔹 Numeric Variable Binning

CAIM (auto-supervised) or manual binning to prepare numeric data for rule mining.

Automatic method requires a target variable for guided discretization.

🔹 Association Rule Mining

Employ the Apriori algorithm to discover significant rules.

Use Class Association Rules (CARs) to focus on target outcomes.

Apply rule cleaning (redundancy removal, significance testing, maximal rule selection).

🔹 Visualization & Reporting

Visualize rules via interactive graphs, support-confidence-lift plots, and network views.

Display distributions and rule summaries through the Shiny interface.

💻 Technical Design
🧩 R6 Object-Oriented Architecture

Central class: CustomerSegmenter encapsulates data validation, binning, mining, and visualization.

Supports reuse, extensibility, and defensive programming for real-world deployment.

⚡ Performance Optimization

Uses vectorization and reactive programming for fast processing.

Integrates clean error handling and logging for robust analysis.

🖥️ Shiny Dashboard

Upload any CSV dataset and explore rules interactively.

Dynamic user controls for support/confidence thresholds, binning methods, and variable selection.

Multiple tabs for data distribution, rule summaries, interactive tables, and visual analytics.

📊 Tools & Libraries

Core R Packages:
arules, arulesViz, arulesCBA, discretization, R6, shiny, DT, ggplot2

🧠 Key Takeaways

Demonstrates a full data mining workflow from raw data to visual insights.

Integrates advanced R programming concepts—R6, vectorization, and Shiny reactivity.

Delivers a scalable, interpretable, and interactive tool for customer behavior analytics.
