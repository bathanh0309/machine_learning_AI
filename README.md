# loading ...

machine_learning/
├── README.md
├── requirements.txt
│
├── 01_supervised_learning/
│   ├── regression/
│   │   ├── linear_regression/
│   │   │   ├── simple_linear_regression.ipynb
│   │   │   ├── multiple_linear_regression.ipynb
│   │   │   ├── polynomial_regression.ipynb
│   │   │   └── regularization_comparison.ipynb
│   │   ├── advanced_regression/
│   │   │   ├── ridge_lasso_elasticnet.ipynb
│   │   │   ├── svr.ipynb
│   │   │   └── gradient_boosting_regression.ipynb
│   │   └── README.md
│   │
│   └── classification/
│       ├── logistic_regression/
│       │   ├── binary_classification.ipynb
│       │   ├── multiclass_classification.ipynb
│       │   └── README.md
│       ├── decision_trees/
│       │   ├── decision_tree_classifier.ipynb
│       │   ├── tree_visualization.py
│       │   └── README.md
│       ├── ensemble_methods/
│       │   ├── random_forest.ipynb
│       │   ├── xgboost_tutorial.ipynb
│       │   ├── lightgbm_tutorial.ipynb
│       │   ├── catboost_tutorial.ipynb
│       │   └── voting_classifier.ipynb
│       ├── svm/
│       │   ├── svm_linear.ipynb
│       │   ├── svm_kernel_tricks.ipynb
│       │   └── README.md
│       ├── naive_bayes/
│       │   ├── gaussian_nb.ipynb
│       │   ├── multinomial_nb_text.ipynb
│       │   └── README.md
│       └── knn/
│           ├── knn_classifier.ipynb
│           └── distance_metrics.py
│
├── 02_unsupervised_learning/
│   ├── clustering/
│   │   ├── kmeans/
│   │   │   ├── kmeans_implementation.ipynb
│   │   │   ├── elbow_method.py
│   │   │   └── README.md
│   │   ├── hierarchical/
│   │   │   ├── agglomerative_clustering.ipynb
│   │   │   └── dendrogram_visualization.py
│   │   ├── dbscan/
│   │   │   ├── density_based_clustering.ipynb
│   │   │   └── README.md
│   │   └── gaussian_mixture/
│   │       ├── gmm_clustering.ipynb
│   │       └── README.md
│   │
│   └── dimensionality_reduction/
│       ├── pca/
│       │   ├── pca_implementation.ipynb
│       │   ├── pca_visualization.py
│       │   └── README.md
│       ├── tsne/
│       │   ├── tsne_visualization.ipynb
│       │   └── README.md
│       ├── umap/
│       │   ├── umap_embedding.ipynb
│       │   └── README.md
│       └── autoencoders/
│           ├── autoencoder_dimensionality_reduction.ipynb
│           └── README.md
│
├── 03_feature_engineering/
│   ├── feature_selection/
│   │   ├── filter_methods.ipynb
│   │   ├── wrapper_methods.ipynb
│   │   ├── embedded_methods.ipynb
│   │   └── README.md
│   ├── feature_extraction/
│   │   ├── text_features.ipynb
│   │   ├── image_features.ipynb
│   │   └── README.md
│   └── feature_transformation/
│       ├── scaling_normalization.ipynb
│       ├── encoding_categorical.ipynb
│       └── README.md
│
├── 04_model_evaluation/
│   ├── cross_validation/
│   │   ├── kfold_cv.ipynb
│   │   ├── stratified_cv.ipynb
│   │   └── time_series_cv.ipynb
│   ├── metrics/
│   │   ├── classification_metrics.ipynb
│   │   ├── regression_metrics.ipynb
│   │   ├── clustering_metrics.ipynb
│   │   └── README.md
│   └── hyperparameter_tuning/
│       ├── grid_search.ipynb
│       ├── random_search.ipynb
│       ├── bayesian_optimization.ipynb
│       └── optuna_tutorial.ipynb
│
├── 05_pipelines/
│   ├── sklearn_pipelines/
│   │   ├── basic_pipeline.ipynb
│   │   ├── column_transformer.ipynb
│   │   └── custom_transformers.py
│   └── feature_union/
│       ├── combining_features.ipynb
│       └── README.md
│
├── projects/
│   ├── 01_kaggle_titanic/
│   │   ├── README.md
│   │   ├── eda.ipynb
│   │   ├── feature_engineering.ipynb
│   │   ├── modeling.ipynb
│   │   ├── submission.csv
│   │   └── reports/
│   ├── 02_house_price_prediction/
│   ├── 03_customer_segmentation/
│   ├── 04_credit_card_fraud_detection/
│   └── 05_recommendation_system/
│
├── algorithms_from_scratch/           # Implement từ đầu
│   ├── linear_regression_scratch.py
│   ├── logistic_regression_scratch.py
│   ├── decision_tree_scratch.py
│   ├── kmeans_scratch.py
│   ├── pca_scratch.py
│   └── README.md
│
├── datasets/                          # Sample datasets
│   ├── README.md
│   └── .gitkeep
│
└── utils/
    ├── data_processing.py
    ├── visualization.py
    ├── model_evaluation.py
    └── README.md
