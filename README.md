#  GMR-CNN-LSTM

This project develops an image-based deep learning framework for short-term regional coincidence factor forecasting of public EV charging infrastructure.

## Citations

If this project is helpful to your research, please cite :

> Qian, Y., Long, R., Chen, H., Zhou, J., Huang, Z., & Wang, X. (2026). Image-based prediction of public charging coincidence for flexible grid dispatch. Renewable Energy, 126718.


## Data Description

The data was aggregated both temporally (hourly) and spatially (by traffic zones), with variance tests and zero-value filtering applied to exclude low-activity regions.
The final dataset includes :

* **Charging data**: occupancy, duration, and volume
* **Environmental context**: weather conditions
* **Spatial features**: adjacency matrices, distances
* **Static attributes**: Points of Interest, area size, and road length


## Acknowledgement

The project is based on the following repositories, from which you can explore more about the models and methods by clicking on the respective links :

* UrbanEV (Public): [https://github.com/IntelligentSystemsLab/UrbanEV.git]
 If this project is helpful to your research, please cite :
> Li, H., Qu, H., Tan, X. et al. (2025). UrbanEV: An Open Benchmark Dataset for Urban Electric Vehicle Charging Demand Prediction. Scientific Data. [Paper in Spring Nature](https://doi.org/10.1038/s41597-025-04874-4)

* mtf-deep-dive (Public): [https://github.com/michaelhoarau/mtf-deep-dive.git]
If this project is helpful to your research, please cite :
>Liu, Lu.; Wang, Zhiguang (2018) Encoding temporal Markov dynamics in graph for visualizing and mining time series, Arxiv.


More updates will be posed in the near future! Thank you for your interest.
