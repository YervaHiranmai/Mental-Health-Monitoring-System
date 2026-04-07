Mental Health & Well-Being Monitoring System for Children – An unsupervised machine learning solution for early detection of mental health risks in students using routine survey and behavioral data.
Rising academic pressure, social media exposure, and post-pandemic stress have made anxiety, depression, and emotional dysregulation increasingly common among children and adolescents. Traditional screening is slow, subjective, and hampered by stigma. This project delivers a scalable, automated, and privacy-friendly early-warning system that schools and counselors can deploy immediately.
Key Highlights
• Analyzes large anonymized datasets (~27,565 records) containing self-reported symptoms, stress levels, sleep patterns, academic pressure, and social support indicators.
• Complete end-to-end pipeline: missing-value handling, Isolation Forest outlier removal, MinMax scaling, and dimensionality reduction (PCA/t-SNE) for visualization.
• Applies three robust unsupervised clustering algorithms – K-Means, DBSCAN, and Agglomerative Hierarchical Clustering – to discover natural risk groups without any labeled clinical data.
• Achieves strong, consistent performance across all methods:
– Silhouette Score: 0.740
– Davies-Bouldin Index: 0.402
– Calinski-Harabasz Index: ≈107,303
• Successfully separates children into high-risk clusters (depression prevalence ≈79%) and low-risk clusters (≈21%), enabling targeted early intervention.
• Interactive Streamlit web dashboard allows real-time CSV upload, instant clustering, adjustable parameters, and clear visual risk profiles – perfect for teachers, counselors, and administrators.
• Rich visualizations: 2D/3D PCA scatter plots, cluster-wise depression rate bar charts, and dendrograms for interpretability.
Why unsupervised? Labeled mental health data is expensive and rarely available at scale. This system works with the surveys schools already collect, making it practical, cost-effective, and immediately deployable worldwide.
