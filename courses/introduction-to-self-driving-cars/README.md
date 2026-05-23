# Introduction to Self-Driving Cars

## Course Summary

This course was completed as part of the Master’s Degree in Artificial Intelligence program. The linked projects focus on foundational self-driving car algorithms: histogram-filter localization in a discrete world, A* route planning on road-network graphs, and traffic-light state classification from RGB images. Together, they show probabilistic state estimation, search-based planning, and perception logic for safety-relevant driving scenarios.

## Completed Projects

| Project | Repository | Description |
|---|---|---|
| Project 5 | [Repository](https://github.com/gour6380/HistogramFilterLocalization) | Localizes a robot with probabilistic grid beliefs. |
| Project 6 | [Repository](https://github.com/gour6380/AStarRoutePlanner) | Finds shortest routes on road-network graphs with A* search. |
| Project 8 | [Repository](https://github.com/gour6380/TrafficLightClassifier) | Classifies traffic lights with HSV-based computer vision rules. |

### Project Details

#### Project 5: Histogram Filter Localization

**High-level goal:** Implement a 2D histogram filter that tracks a robot’s belief distribution as it moves and senses colors in a cyclic discrete world.

**Technologies used:** Python, probability grids, histogram filtering, cyclic motion update, blur model, color-sensor update, normalization logic, project tests

**Scope:** The repository implements the core localization pieces: shifting beliefs across a wraparound grid, applying uncertainty through blur, updating likelihoods from sensed colors, and normalizing posterior probabilities. It also includes testing scaffolds and a simulation class skeleton for extending the localization workflow.

#### Project 6: A* Route Planner

**High-level goal:** Compute shortest paths between selected intersections on predefined road-network maps using A* search and distance-based heuristics.

**Technologies used:** Python, Jupyter Notebook, A* search, `PathPlanner` class, road-network graph maps, Euclidean distance heuristic, route reconstruction

**Scope:** The notebook implements route planning around a `PathPlanner` class that tracks frontier nodes, expands neighboring intersections, combines path cost with a heuristic estimate, and reconstructs the final route. The workflow validates shortest-path behavior on predefined map graphs.

#### Project 8: Traffic Light Classifier

**High-level goal:** Classify traffic-light RGB images as red, yellow, or green with an interpretable rule-based pipeline that avoids red-to-green safety errors.

**Technologies used:** Python, Jupyter Notebook, OpenCV, NumPy, Matplotlib, HSV color space, 32x32 image standardization, one-hot labels, Udacity traffic-light image dataset

**Scope:** The notebook resizes images, one-hot encodes labels, masks dark background pixels, center-crops the signal, converts to HSV, and compares brightness in the top, middle, and bottom regions to infer the active light. It reports 98.65% test accuracy, 293 of 297 correct predictions, four remaining misclassifications, and zero red-as-green errors.

## Certificate

![Certificate](../../certificates/images/introduction-to-self-driving-cars.png)
