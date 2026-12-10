
Applied AI Solutions for Business and Technology<br>
Neha Nagavada<br>
Reflection section<br>

What you learned across all modules<br>
Ans: In all modules of CIS 5523, I was able to learn about building, evaluating, and deployment of end-to-end machine learning solutions for both tabular and text data. From my introduction to binary classification using the MNIST data set, I learned the importance of not relying on accuracy alone since it is misleading when dealing with an imbalanced data set, and how precision, recall, F1-score and ROC-AUC curves give more information regarding the performance of models. Learning about Support Vector Machines, Decision Trees and Random Forests gave me insights on how to strike a balance between the interpretability of models by comparing linear hyperplanes and non-linear RBF kernel with rule-based decision trees that have to undergo some form of pruning to ensure they do not overfit. From the dimensionality reduction module, I learned that linear projections such as PCA help maintain global variance to speed up the training process and eliminate multicollinearity while non-linear methods like t-SNE work best when it comes to visualizing clusters. <br>

Skills you developed (e.g., data preprocessing, model tuning, visualization)<br>
Ans: Data Pre-processing and Data Leakage Prevention: Splitting the datasets before any transformations take place to prevent data leakage, loading and inspecting benchmark datasets (fetch_openml('mnist_784') and Hugging Face ucirvine/sms_spam), and conducting feature scaling in order to help convergence of gradient-based methods (Support Vector Machines and neural networks) with no feature range distortion.<br>

Natural Language Processing and Text Vectorization: Cleaning of raw, unstructured text data through lowercasing, removing punctuation marks, deleting stopwords and sentence tokenizing, and transformation of SMS messages into feature vectors using Bag-of-Words (CountVectorizer).<br>

Dimensionality Reduction and Feature Compression: Orthogonalizing correlated features and reducing dimensionality with Principal Component Analysis (by retaining 95% of variance in order to reduce noise, multicollinearity, storage costs, and speed up SGDClassifier training by factor 5), as well as non-linear manifold learning (t-SNE, LLE, MDS, and LDA) in order to discover clusters in low-dimensional space.<br>

Model Architecture and Ensemble Creation: Implementation and comparison of different model families in Scikit-Learn (SGDClassifier, LinearSVC, kernelized SVC with RBF and polynomial kernels, DecisionTreeClassifier, and RandomForestClassifier), as well as designing Artificial Neural Networks in TensorFlow/Keras (Sequential models with Dense, ReLU, Dropout and sigmoid layers compiled with adam and binary_crossentropy).<br>

Hyperparameter Tuning and Regularization: Hyperparameter optimization with randomized cross-validation search, tuning decision threshold using cross-validation decision scores, and regularization of non-parametric decision trees and neural networks with structural pruning, dropout and validation splitting (model.fit()).<br>

Error Analysis and Model Evaluation: Going beyond flawed accuracy on imbalanced data and interpreting confusion matrix, precision, recall, F1-scores, and ROC-AUC curves in order to make trade-off between false positives and false negatives in accordance with business priorities.<br>

Visualization and Model Explainability: Creating visual diagnostics with Matplotlib and Keras including 2D cluster embedding visualization based on PCA and t-SNE (plot_digits()), coordinate mesh-grid decision boundaries for Random Forest ensembles, scatter plot of actual vs. predicted values, accuracy curves for training and validation, and tf.keras.utils.plot_model() diagram of network architecture.<br>

How these projects prepare you for real-world ML tasks<br>
Ans: These practical assignments fully reflect the process and approach that should be taken in the engineering environment when working on machine learning tasks. Instead of using complicated deep learning algorithms, I have learned how to create quick and understandable models. For instance, creating a baseline based on Decision Trees for an industry that requires the model to be explained, for example, credit rating, or using SVM and text vectorization for automated customer support ticket categorization and sentiment analysis. In addition, analyzing the cost of false positive and false negative decisions enables me to take into consideration business risk when working with such tasks as fraud detection, customer churn prediction, or spam filtering.<br>

AI Statement (Write a paragraph on how you used Generative AI for these projects)<br>
Ans:In these assignments, I have utilized Generative AI (Gemini and Google Colab Composer) only as an additional assistant for explanations, coding help, and debugging while performing all modeling and analysis on my own. For explanations, I have raised AI-specific questions in order to understand the theoretical differences such as PCA vs. t-SNE, the concept of kernel tricks in SVM, class imbalance in ROC-AUC, and perceptrons architecture. For coding help, I have sought AI assistance to structure the Scikit-Learn pipelines along with feature scaling and randomized hyperparameter tuning, as well as Matplotlib plotting including coordinate mesh-grid decision boundaries, 2-D dimensional reduction clustering, and Keras plot_model() architecture visualization. For debugging, I have used AI to resolve any issues related to runtime and environment in Google Colab such as importing missing libraries (numpy, RandomForestClassifier, DecisionTreeClassifier), handling the mismatch in shape of parameters, SVM convergence warning due to un-normalized features, and enabling %load_ext tensorboard. Each and every code snippet suggested by AI has been independently checked, run, tested, and verified by me in Google Colab.<br>

Projects completed in this course:<br>
Project 1 Chapter 1: Machine Learning Review<br>
Project 2 Chapter 3: Classification<br>
Project 3 Chapter 5: Support Vector Machines<br>
Project 4 Chapter 6: Decision Trees<br>
Project 5 Chapter 8: Dimensionality Reduction<br>
Project 6 Chapter 10: Artificial Neural Networks<br>
Project 7 Chapter 16: Natural Language Processing<br>
Link to the Project Notebooks:<br> 
[Link to Project on Google](https://drive.google.com/drive/folders/19NH7Ylxt4SyBIS4r1fbU3I9l1RXjhHX_?usp=drive_link)
