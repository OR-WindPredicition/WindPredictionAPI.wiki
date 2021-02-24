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

# Training script

 