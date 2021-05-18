## 7.0 Algorithm Schemes

### Machine Learning
Preliminary testing will use a k-nearest neighbours (kNN) model however it is not expected that this model will produce sufficient results for the project.  
Based on other published works in this research area, a support-vector machine (SVM) model will also be implemented to try and improve reliability and accuracy of the model.  
Testing will be required to determine whether the model is accurate enough to use a regression model with rounding to the nearest occupant count or whether classification is a more suitable method and occupancy count should be grouped in intervals of 0, 1-2, 3-5, 6-10 people for example.

### Kalman Filtering
The project will utilise Kalman filtering to smooth the output to decrease the effect of noise in sensor readings and to allow the occupancy indicator to be more reliable.