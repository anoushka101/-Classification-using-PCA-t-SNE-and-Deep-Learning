# Classification using PCA, t-SNE, and Deep Learning

A comprehensive machine learning project implementing dimensionality reduction techniques (PCA and t-SNE) combined with deep learning architectures for classification tasks.

## Project Overview

This project explores the application of dimensionality reduction methods alongside deep neural networks to perform classification on high-dimensional datasets. The implementation demonstrates how PCA (Principal Component Analysis) and t-SNE (t-distributed Stochastic Neighbor Embedding) can be used for feature extraction, data visualization, and preprocessing before feeding data into deep learning models.

## Dataset used

https://github.com/zalandoresearch/fashion-mnist/blob/master/README.md


## Features

- **Principal Component Analysis (PCA)**: Linear dimensionality reduction technique that transforms data while preserving maximum variance
- **t-SNE Visualization**: Non-linear dimensionality reduction for visualizing high-dimensional data in 2D/3D space
- **Deep Learning Classification**: Neural network architectures for classification tasks
- **Comparative Analysis**: Performance comparison between different dimensionality reduction approaches
- **Visualization Tools**: Scatter plots, component analysis, and clustering visualizations

## Technologies Used

- **Python**: Primary programming language
- **Jupyter Notebook**: Interactive development environment
- **scikit-learn**: For PCA implementation and preprocessing
- **TensorFlow/Keras or PyTorch**: Deep learning framework for neural networks
- **NumPy**: Numerical computing operations
- **Pandas**: Data manipulation and analysis
- **Matplotlib/Seaborn**: Data visualization libraries

## Methodology

### Dimensionality Reduction

**PCA (Principal Component Analysis)**
- Reduces data dimensionality while preserving variance
- Eliminates multicollinearity in features
- Creates uncorrelated principal components through linear transformation

**t-SNE (t-distributed Stochastic Neighbor Embedding)**
- Non-linear dimensionality reduction technique
- Preserves local structure and relationships in data
- Effective for visualizing clusters and patterns in high-dimensional data

### Deep Learning Architecture

The project implements deep neural networks for classification, potentially using:
- Dense (fully connected) layers
- Activation functions (ReLU, softmax)
- Dropout for regularization
- Optimization algorithms (Adam, SGD)

## Installation
**Clone the repository**
git clone https://github.com/anoushka101/Classification-using-PCA-t-SNE-and-Deep-Learning.git
cd Classification-using-PCA-t-SNE-and-Deep-Learning

**Install required dependencies**
pip install numpy pandas scikit-learn matplotlib seaborn tensorflow jupyter

## Results

The project provides insights into:
- Optimal number of principal components for classification
- Cluster separation quality using t-SNE
- Classification accuracy with different preprocessing techniques
- Visualization of decision boundaries and feature importance

## Key Learnings

- PCA is effective for linear dimensionality reduction and computational efficiency
- t-SNE excels at revealing non-linear relationships and cluster structures
- Dimensionality reduction can improve deep learning model performance and training speed
- Proper preprocessing is crucial for achieving optimal classification results

## Contributing

Contributions are welcome! Feel free to:
- Report bugs or issues
- Suggest new features or improvements
- Submit pull requests

## License

This project is open source and available for educational and research purposes.

## Author

**anoushka101**
- GitHub: [@anoushka101](https://github.com/anoushka101)



