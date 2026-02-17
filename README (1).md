## Advanced Big Data and Data Mining (MSCS-634-B01) - Second Bi-term

## 12 Feb 2025

## Lab 2: Classification Using KNN and RNN Algorithms

# Purpose of the Lab Work

This lab was designed to assess and contrast how two machine learning classifiers — K-Nearest Neighbors (KNN) and Radius Neighbors (RNN) — perform when applied to the Wine Dataset available through sklearn's Python library. The central objective was to explore the impact of varying parameters, specifically the neighbor count in KNN and the search radius in RNN, on each model's predictive accuracy. Beyond that, the lab aimed to produce meaningful visualizations and build intuition around how tuning classifier settings shapes overall prediction outcomes. Ultimately, the goal was to draw conclusions about which classifier is better suited to data with particular structural and distributional properties.

# Key Insights from Model Results and Observations

When testing KNN, peak accuracy reached 97.22%, occurring when k was set to 15 neighbors. This result underscores how critical it is to choose the right k, since a well-balanced value guards against both overfitting and underfitting. RNN, however, topped out at just 38.89% accuracy even at its best-performing radius of 350, suggesting the algorithm struggles with this particular dataset — likely because the Wine data responds better to having a defined number of neighbors rather than a distance-based boundary. The gap between the two models makes it evident that KNN handles this dataset far more effectively, especially where the data forms clear, well-separated groupings. RNN, by contrast, tends to shine in scenarios involving more irregular or non-linearly distributed data.

# Challenges Encountered and Solutions Applied

One of the main difficulties throughout this lab was pinpointing parameter values that would deliver the best results for each classifier. Extensive experimentation led to identifying k=15 as the sweet spot for KNN and a radius of 350 for RNN. Comparing the two models also posed its own challenge, given how dramatically RNN underperformed, which reinforced how the Wine dataset's nature favors a neighbor-count approach over a radius-driven one. A further consideration was that both algorithms are susceptible to variations in feature scale, so StandardScaler was used to normalize the data and ensure every feature carried equal weight in distance computations, ultimately making both models more dependable.

# Conclusion

Working through this lab offered valuable perspective on how classifier parameters directly shape model outcomes. KNN emerged as the stronger performer for the Wine dataset, whereas RNN appears better positioned for datasets with more complex or uneven boundaries. Going forward, it would be worthwhile to experiment with a wider parameter range, test different distance metrics, or benchmark additional classification algorithms to uncover approaches that deliver stronger accuracy and generalizability on comparable datasets.
