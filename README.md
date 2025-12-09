Introduction
In this analysis, we aim to forecast Octopus Energy Customer electricity demand. The approach is divided into two key parts:
Identifying Customers with Electric Vehicles (EVs):
The first step focuses on distinguishing customers likely to own electric vehicles based on their energy usage patterns. This involves analyzing half-hourly consumption data and identifying characteristic trends such as spikes in evening or overnight usage that may indicate EV charging pattern.

Modeling to Predict Next-Day Demand:
The second part of the analysis builds a forecasting model to predict next-day electricity demand. This uses features such as historical usage between 1 Dec 2022 and 31 Dec 2022, temperature, wind speed, solar radiation time series data. XGBoost is used as the predictive model due to its high performance and robustness in handling structured data.

This approach supports more targeted demand predictions which is an essential component for utilities managing growing EV adoption and grid planning.
