🎵 Amazon Music Clustering
Unsupervised Machine Learning for Song Grouping & Audio Insights

🧠 Overview
With millions of tracks on Amazon Music, manually tagging genres or moods is nearly impossible.
This project uses unsupervised machine learning to automatically cluster songs based on audio features such as:


Tempo


Energy


Danceability


Loudness


Valence


Acousticness


Speechiness


Instrumentalness


This approach reveals hidden musical patterns, helping with playlist creation, recommendation systems, and trend analysis — without requiring any human labels.

🚀 Key Features


🎧 Automatic Song Grouping using K-Means


📊 Interactive Streamlit Dashboard


🔻 Dimensionality Reduction (PCA / t-SNE)


📈 Cluster Evaluation Metrics (Silhouette, Davies-Bouldin)


🔧 Dynamic Feature Scaling (Standard / MinMax)


📥 Downloadable Clustered Dataset (CSV)


🔥 Visual Analytics: Elbow Curve, Heatmaps, Boxplots, PCA Plots



🧩 Project Pipeline
1️⃣ Data Exploration & Cleaning


Load dataset: amazon_music_clusters_all_methods.csv


Remove duplicates & handle missing values


Select numeric features


Apply StandardScaler or MinMaxScaler



2️⃣ Feature Selection
Features used for clustering:
danceability, energy, loudness, speechiness,
acousticness, instrumentalness, liveness, valence,
tempo, duration_ms


3️⃣ Dimensionality Reduction
✔ PCA – For linear feature compression
✔ t-SNE – For nonlinear relationships (optional)
Used to generate:


2D PCA plots


3D interactive scatter plots (Plotly)



4️⃣ Clustering Techniques
Primary method: K-Means
Additional methods supported:


DBSCAN (density-based clustering)


Hierarchical Clustering (with dendrograms)


Optimal number of clusters determined by:


Elbow Curve


Silhouette Score



5️⃣ Evaluation Metrics
MetricMeaningIdealSilhouette ScoreCluster separation qualityHigherDavies-Bouldin IndexCluster similarityLowerInertiaCompactnessLower

6️⃣ Visualization Toolkit


📉 Elbow Curve


🎨 PCA Scatter Plot (2D & 3D)


🔥 Feature Heatmap by Cluster


📊 Boxplots for Feature Distributions



7️⃣ Final Analysis
The final output includes:


Assigned cluster labels


Cluster descriptions like:


Cluster 0 → High energy + loudness → Party / Workout  
Cluster 1 → High acousticness → Chill / Relaxing  
Cluster 2 → High speechiness → Rap / Podcasts  

Export available as:

amazon_music_clustered_data.csv


📈 Streamlit Dashboard Preview
The interactive app includes:


Sidebar for scaler selection


Choose number of clusters


Real-time metric updates


PCA 2D & 3D visualizations


Cluster-wise feature comparisons


Data download section



🧮 Tech Stack
CategoryToolsLanguagePython 3.xDatapandas, NumPyMLscikit-learnVisualsmatplotlib, seaborn, plotlyAppStreamlitMethodsKMeans, DBSCAN, PCA, Silhouette Score

💡 Business Applications
🎧 Personalized Playlists
Automatically create playlists with similar sound profiles.
🔍 Recommendation Systems
Suggest new tracks based on cluster similarity.
🎤 Artist/Genre Analysis
Identify similar artists, genres, or potential collaborations.
📈 Market Insights
Understand user behavior, preferences, and trend shifts.

🧠 Insights & Results


Identified strong, meaningful clusters such as:


Party / High Energy


Acoustic / Chill Vibes


Speech-heavy (Rap/Podcasts)




Clear visual separation with PCA


High clustering performance (good Silhouette scores)


Fully interactive dashboard for exploration



📁 Repo Structure (Suggested)
📦 Amazon-Music-Clustering
 ┣ 📂 data
 ┃ ┗ amazon_music_clusters_all_methods.csv
 ┣ 📂 src
 ┃ ┣ data_cleaning.py
 ┃ ┣ clustering.py
 ┃ ┣ visualization.py
 ┃ ┗ utils.py
 ┣ 📂 app
 ┃ ┗ streamlit_app.py
 ┣ 📜 README.md
 ┗ 📜 requirements.txt

