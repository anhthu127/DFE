## Supervised Learning and UnSupervised Learning

### Supervised Learning
- Supervised Learning is like learning with a teacher
- The goal is for the model to learn the mapping between inputs and outputs so that it can make predictions on new - unseen data
- How does it work?
    - Feed the model data + correct labels (answers)
    - Model makes predictions
    - Compare predictions with the correct labels (answers)
    - Adjust weights using an optimization algorithm
    - Repeat until error is minimized
- Types of Supervised Learning:
    - Classification:Categorizing data into predefined classes (spam detection, image recognition)
    - Regression: Predicting continuous numerical values ( house prices, stock prices, temperature forecasting)

### Unsupervised Learning
- Unsupervised Learning is like learning without a teacher
- The goal is to uncover hidden patterns, structures, or groupings within the data
- How does it work?
    - Feed the model only raw data
    - Model analyzes the structure
    - It tries to group, compress, or find relationships without external guidance
- Types of Unsupervised Learning
    - Clustering: Grouping similar data points together
    - Dimensionality Reduction: Compressing data while preserving important information (PCA - Principal Component Analysis)
    - Generative Modeling: Learning the structure of data to generate brand new samples


### Why do we split data into train, validation and test sets.
- Prevent-overfitting: Testing a model on data it already trained on leads to **overfitting**—where the model memorizes specific answers instead of learning general rules
- Training set: The largest portion of data, used continuously by the model to observe examples and adjust its weights
- Validation set: Used iteratively during development to compare model variants and tune **hyperparameters** (e.g., learning speed, model size)
- Test set: Kept locked away and evaluated **only once** at the very end to provide an unbiased final measure of real-world performance
- Data Leakage and Spliting Ratios: Standard split ratios are **70% / 15% / 15%** for smaller datasets and **98% / 1% / 1%** for massive datasets.Developers must prevent **data leakage** so validation and test scores remain trustworthy


