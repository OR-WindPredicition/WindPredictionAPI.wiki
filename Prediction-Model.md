# Prediction Model
The prediction model will be a linear regression model, which predicts the 'generated power' of a given weather forecast. Since we are able to receive weather forecasts up to 5 days into the future, we are indirectly able to predict the generated power (kWh) for the coming 5 days. OpenWeatherMap gives us a weather prediction every 3 hours for up to 5 days, which means our model can predict the generated power in steps of 3 hours, based on the forecast. 

# Training features
The features that we will be training the dataset on are as follows:

- Temperature (°)
- Humidity (%)
- Air pressure (hPa)
- Wind speed (km/h)
- Wind degrees (°)
- Weather ID (int)
- [The estimated wind power generated](https://www.windpowerengineering.com/calculate-wind-power-output/) (kW) 

# Training script
OpenRemote requested us to make this device learn from its own predictions. So far we have come up with one feasible way to let the network learn from itself. In our solution, we store all of the predictions that the model has made in a temporary dataset. Once enough time has passed and the prediction is currently ongoing, we can request the actual currently generated power and merge this into the temporary dataset too. We would be able to train this model on weekends, or on a secondary server and upload it once it is finished training with the new data. 
 