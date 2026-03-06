# Near-Earth Asteroid Risk Analysis

## Project Overview

This project analyzes data about near-Earth asteroids to understand their size, velocity, distance from Earth, and potential hazard risk. Using data analysis and visualization, the project explores patterns in asteroid characteristics and identifies objects that may pose higher risk.

## Tools and Libraries Used

* Python
* Pandas
* Matplotlib
* Seaborn
* Jupyter Notebook

## Dataset

The dataset used in this project comes from a Kaggle dataset based on observations from **NASA** near-Earth object records. It contains information such as:

* Asteroid name and ID
* Estimated diameter
* Relative velocity
* Miss distance from Earth
* Hazard classification

## Analysis Performed

The following analyses were conducted:

1. Identification of potentially hazardous asteroids
2. Asteroid size distribution analysis
3. Relationship between asteroid size and hazard classification
4. Identification of the closest asteroids to Earth
5. Detection of the fastest asteroids
6. Creation of a custom **risk score** based on asteroid size, velocity, and distance

## Key Visualizations

### Potentially Hazardous Asteroids

![Hazardous Asteroids](visuals/hazardous_asteroids.png)

### Asteroid Size Distribution

![Asteroid Size Distribution](visuals/asteroid_size_distribution.png)

### Top 10 Highest Risk Asteroids

![Highest Risk Asteroids](visuals/highest_risk_asteroids.png)

## Key Findings

* Most near-Earth asteroids are very small (less than 1 km in diameter).
* Only a small portion are classified as potentially hazardous.
* Larger asteroids are rare but pose greater potential danger.
* A custom risk score helps identify asteroids that combine large size, high velocity, and close distance to Earth.

## Conclusion

The analysis shows that while thousands of asteroids pass near Earth, only a small fraction present significant risk. Monitoring asteroid size, speed, and distance is essential for planetary defense and space safety.

## Project Structure

data/ → dataset
notebooks/ → Jupyter analysis notebook
visuals/ → saved visualizations
README.md → project description
