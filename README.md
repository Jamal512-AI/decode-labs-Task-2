📈 Project Overview
While my previous work focused on "White-Box" logic engines, this project explores the K-Nearest Neighbors (KNN) algorithm. By utilizing the classic Iris Benchmark dataset, I developed a pipeline that transforms raw data into reliable predictions using a structured IPO (Input-Process-Output) framework.

🛠️ Technical Highlights
1. Feature Scaling
To ensure a balanced, spherical distribution of data, I implemented StandardScaler. This step was critical to prevent any single feature (such as petal length) from disproportionately influencing the model's distance calculations.

2. Hyperparameter Tuning (The Elbow Method)
Rather than choosing an arbitrary 'K' value, I mapped the Error Rate vs. K Value. By identifying the "Elbow" in the graph, I pinpointed the optimal K value that balances the model—avoiding both noisy overfitting and generic underfitting.

3. Strategic Validation
To move beyond basic accuracy, I utilized a Confusion Matrix to validate performance.

Weighted F1-Score: 1.00

Precision/Recall: Perfect scores across all classes.

Result: Zero False Positives and Zero False Negatives.

🏗️ Architecture & Tools
Algorithm: K-Nearest Neighbors (KNN)

Frameworks: Scikit-Learn, NumPy, Pandas

Visualization: Matplotlib/Seaborn (Error Rate graphs & Confusion Matrices)

Standardization: Z-score normalization via StandardScaler

🧠 Connection to AI/ML Engineering
Mastering supervised learning pipelines is the bedrock for more advanced domains. The principles of data normalization, validation, and hyperparameter tuning applied here are the same fundamentals required for:

Fine-tuning Large Language Models (LLMs)

Developing Enterprise Document Q&A (RAG) systems

Architecting Computer Vision models

🚀 What's Next?
Having conquered heuristic logic and basic supervised learning, I am moving into the next phase of the curriculum: Deep Learning and Convolutional Neural Networks (CNNs).
