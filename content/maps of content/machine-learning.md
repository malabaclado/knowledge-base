---
title: Machine Learning Models — Map of Content
description: Atomic taxonomy of foundational machine learning algorithms and derivatives for data science.
tags:
  - moc[]()
  - machine-learning
  - data-science
draft: false
---

# Machine Learning Models — Map of Content

## 1. Supervised Learning: Linear & Generalized Linear Models
* **Linear Regression**
  * [[Ordinary Least Squares (OLS)]]
  * [[Weighted Least Squares (WLS)]]
  * [[Generalized Least Squares (GLS)]]
  * [[Polynomial Regression]]
  * [[Stepwise Regression]]
* **Regularized Linear Models**
  * [[Ridge Regression (L2)]]
  * [[Lasso Regression (L1)]]
  * [[ElasticNet]]
  * [[Least Angle Regression (LARS)]]
  * [[Huber Regressor]]
  * [[Quantile Regression]]
* **Logistic & Generalized Linear Models (GLMs)**
  * [[Binary Logistic Regression]]
  * [[Multinomial Logistic Regression (Softmax)]]
  * [[Ordinal Logistic Regression]]
  * [[Poisson Regression]]
  * [[Negative Binomial Regression]]
  * [[Gamma Regression]]
  * [[Tweedie Regression]]
* **Linear Discriminant & Projection Classifiers**
  * [[Linear Discriminant Analysis (LDA)]]
  * [[Quadratic Discriminant Analysis (QDA)]]
  * [[Partial Least Squares Regression (PLSR)]]
  * [[Principal Component Regression (PCR)]]

---

## 2. Supervised Learning: Kernel & Margin-Based Models
* **Support Vector Machines (Classification)**
  * [[Linear Support Vector Classifier (Linear SVC)]]
  * [[Soft-Margin Support Vector Machine (C-SVM)]]
  * [[Kernel Support Vector Machine (RBF SVM)]]
  * [[Polynomial Kernel SVM]]
  * [[Nu-Support Vector Classification (Nu-SVC)]]
* **Support Vector Regression**
  * [[Linear Support Vector Regressor (Linear SVR)]]
  * [[Epsilon-Support Vector Regressor (Epsilon-SVR)]]
  * [[Nu-Support Vector Regression (Nu-SVR)]]
* **Kernel Ridge & Gaussian Processes**
  * [[Kernel Ridge Regression (KRR)]]
  * [[Gaussian Process Regression (GPR)]]
  * [[Gaussian Process Classification (GPC)]]

---

## 3. Supervised Learning: Instance-Based & Probabilistic Models
* **Instance-Based (Lazy Learners)**
  * [[k-Nearest Neighbors Classifier (k-NN)]]
  * [[k-Nearest Neighbors Regressor (k-NN)]]
  * [[Radius Neighbors Classifier]]
  * [[Kernel Density Estimation (KDE)]]
* **Naive Bayes Family**
  * [[Gaussian Naive Bayes]]
  * [[Multinomial Naive Bayes]]
  * [[Bernoulli Naive Bayes]]
  * [[Complement Naive Bayes]]
  * [[Categorical Naive Bayes]]
* **Graphical & Probabilistic Classifiers**
  * [[Bayesian Networks]]
  * [[Hidden Markov Models (HMM)]]
  * [[Conditional Random Fields (CRF)]]

---

## 4. Tree-Based & Ensemble Models
* **Single Decision Trees**
  * [[Classification and Regression Trees (CART)]]
  * [[Iterative Dichotomiser 3 (ID3)]]
  * [[C4.5 Decision Tree]]
  * [[C5.0 Decision Tree]]
  * [[Chi-Square Automatic Interaction Detection (CHAID)]]
  * [[Conditional Inference Trees (CTree)]]
* **Bagging & Random Subspace Ensembles**
  * [[Bootstrap Aggregating (Bagged Trees)]]
  * [[Random Forest]]
  * [[Extremely Randomized Trees (Extra Trees)]]
  * [[Random Patches]]
* **Adaptive & Vanilla Gradient Boosting**
  * [[AdaBoost (Adaptive Boosting)]]
  * [[Gradient Boosting Machine (GBM)]]
  * [[Stochastic Gradient Boosting]]
  * [[Scikit-Learn HistGradientBoosting]]
* **Modern Gradient Boosted Decision Trees (GBDT)**
  * [[XGBoost]]
  * [[LightGBM]]
  * [[CatBoost]]
  * [[NGBoost (Natural Gradient Boosting)]]
* **Meta-Ensembles**
  * [[Hard Voting Classifier]]
  * [[Soft Voting Classifier]]
  * [[Stacking (Stacked Generalization)]]
  * [[Blending]]

---

## 5. Unsupervised Learning: Clustering, Dimensionality Reduction & Anomaly Detection
* **Centroid & Prototype Clustering**
  * [[K-Means]]
  * [[K-Means++]]
  * [[Mini-Batch K-Means]]
  * [[K-Medoids (PAM)]]
  * [[Fuzzy C-Means]]
* **Hierarchical Clustering**
  * [[Agglomerative Hierarchical Clustering]]
  * [[Divisive Hierarchical Clustering (DIANA)]]
  * [[BIRCH]]
* **Density & Graph Clustering**
  * [[DBSCAN]]
  * [[HDBSCAN]]
  * [[OPTICS]]
  * [[Mean Shift]]
  * [[Affinity Propagation]]
  * [[Spectral Clustering]]
* **Probabilistic Mixture Models**
  * [[Gaussian Mixture Models (GMM)]]
  * [[Bayesian Gaussian Mixture Models (Dirichlet Process)]]
* **Linear Dimensionality Reduction & Matrix Factorization**
  * [[Principal Component Analysis (PCA)]]
  * [[Incremental PCA]]
  * [[Kernel PCA]]
  * [[Sparse PCA]]
  * [[Truncated Singular Value Decomposition (SVD)]]
  * [[Non-Negative Matrix Factorization (NMF)]]
  * [[Independent Component Analysis (ICA)]]
  * [[Factor Analysis]]
* **Non-Linear Manifold Learning**
  * [[t-Distributed Stochastic Neighbor Embedding (t-SNE)]]
  * [[Uniform Manifold Approximation and Projection (UMAP)]]
  * [[Isomap]]
  * [[Locally Linear Embedding (LLE)]]
  * [[Multidimensional Scaling (MDS)]]
* **Unsupervised Anomaly & Outlier Detection**
  * [[Isolation Forest]]
  * [[Extended Isolation Forest]]
  * [[One-Class SVM]]
  * [[Local Outlier Factor (LOF)]]
  * [[Elliptic Envelope (Robust Covariance)]]

---

## 6. Time Series, Econometric & Forecasting Models
* **Smoothing & Decomposition**
  * [[Simple Exponential Smoothing (SES)]]
  * [[Holt's Linear Trend Method]]
  * [[Holt-Winters Seasonal Method]]
  * [[STL Decomposition]]
  * [[Prophet]]
* **Autoregressive & Box-Jenkins Family**
  * [[Autoregressive Model (AR)]]
  * [[Moving Average Model (MA)]]
  * [[ARMA]]
  * [[ARIMA]]
  * [[SARIMA]]
  * [[SARIMAX]]
  * [[Vector Autoregression (VAR)]]
  * [[Vector Error Correction Model (VECM)]]
* **Volatility & Heteroskedastic Models**
  * [[ARCH]]
  * [[GARCH]]
  * [[EGARCH (Exponential GARCH)]]
  * [[GJR-GARCH]]
  * [[DCC-GARCH (Dynamic Conditional Correlation)]]
* **State-Space & Regime Models**
  * [[Kalman Filter]]
  * [[Dynamic Linear Models (DLM)]]
  * [[Markov-Switching Autoregression]]

---

## 7. Deep Learning Foundations
* **Feedforward & Tabular Neural Networks**
  * [[Perceptron]]
  * [[Multilayer Perceptron (MLP)]]
  * [[TabNet]]
  * [[FT-Transformer]]
* **Convolutional Architectures**
  * [[1D Convolutional Neural Network (1D-CNN)]]
  * [[2D Convolutional Neural Network (2D-CNN)]]
  * [[ResNet (Residual Network)]]
* **Recurrent & Sequence Models**
  * [[Recurrent Neural Network (RNN)]]
  * [[Long Short-Term Memory (LSTM)]]
  * [[Gated Recurrent Unit (GRU)]]
  * [[Temporal Convolutional Network (TCN)]]
* **Attention & Self-Supervised Architectures**
  * [[Transformer (Encoder-Decoder)]]
  * [[Encoder-Only Transformer (BERT Family)]]
  * [[Decoder-Only Transformer (GPT Family)]]
  * [[Autoencoder (AE)]]
  * [[Variational Autoencoder (VAE)]]