## Cost Prediction Model for Major Cost Breakdown Structures in Project Management 
The cost forecast varies for each Cost Breakdown Structure (CBS) depending on a project’s specific characteristics. This project aims to develop a cost prediction model for each major CBS in project management, tailored to the unique nature of the project.

### Tools Used
* Python, R
* sklearn, matplotlib, scipy, seaborn, umap
### Skills Learned
* Supervised (Support Vector Regression) and unsupervised (Kmeans, Kmedoids(PAM), Kprototype (Kmodes + Kmeans) ML model applications.
* Proficiency in improving the data for better model performance with feature engineering (imputation, scaling, PCA etc).
* Proficiency in using visualization packages.
* Enhanced knowledge of the Project Management Data Domain.

### Steps
* Data cleansing and feature engineering (imputation, feature creation, selection, normalization, scaling, PCA) 
* Cluster historical projects based on available features using K-means clustering technique. 
* After determining the optimal number of clusters (K) based on silhouette coefficients, the projects were grouped into families of relatively homogeneous categories. Within each of these groups, time series prediction was performed utilizing a Support Vector Regression model. The Regression models were evaluated using R^2 and RMSE.
* This hybrid model can predict project costs throughout it's life cycle based on known attributes.
![](https://github.com/krishthw/Data-Science-Projects/blob/main/Images/Hybrid%20Kmeans-SVR.png))
