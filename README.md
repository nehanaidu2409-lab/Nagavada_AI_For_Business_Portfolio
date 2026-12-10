
Applied AI Solutions for Business and Technology<br>
Neha Nagavada<br>
Reflection section<br>

What you learned across all modules<br>
Ans: In all modules of CIS 5523, I was able to learn about building, evaluating, and deployment of end-to-end machine learning solutions for both tabular and text data. From my introduction to binary classification using the MNIST data set, I learned the importance of not relying on accuracy alone since it is misleading when dealing with an imbalanced data set, and how precision, recall, F1-score and ROC-AUC curves give more information regarding the performance of models. Learning about Support Vector Machines, Decision Trees and Random Forests gave me insights on how to strike a balance between the interpretability of models by comparing linear hyperplanes and non-linear RBF kernel with rule-based decision trees that have to undergo some form of pruning to ensure they do not overfit. From the dimensionality reduction module, I learned that linear projections such as PCA help maintain global variance to speed up the training process and eliminate multicollinearity while non-linear methods like t-SNE work best when it comes to visualizing clusters. <br>

Skills you developed (e.g., data preprocessing, model tuning, visualization)<br>
Data Preprocessing & Feature Engineering: Early dataset split to avoid data leakage, normalization of feature values to ensure proper convergence of gradient-based algorithms such as SVMs and neural networks, PCA feature space compression to keep 95% variance and speed up SGDClassifier up to 5×, and transformation of raw SMS text to numerical features through text normalization techniques including lowercasing, punctuation/stopwords removal, tokenization and Bag-of-Words encoding with CountVectorizer.<br>
Model Building & Hyperparameter Tuning: Implementation and comparison of Scikit-Learn classifiers (SGDClassifier, LinearSVC, kernelized SVC, DecisionTreeClassifier, RandomForestClassifier) together with Keras Sequential neural network with ReLU, Dropout and sigmoid layers using adam and binary_crossentropy, along with cross-validation, decision thresholds and regularization for better generalization.<br>
Model Evaluation & Visualization: Diagnosis of errors through confusion matrix, precision/recall trade-offs and ROC/AUC curve plots, and visualization of diagnostic plots with Matplotlib and Keras including 2D cluster projections using PCA, t-SNE, LLE, MDS and LDA, coordinate mesh-grid decision boundaries for Random Forest classifier, actual vs predicted scatter plot, train/validation accuracy curves and tf.keras.utils.plot_model() plots for neural networks' architecture.<br>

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
