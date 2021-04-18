
### System context diagram
The system context diagram gives us an insight into the overall architecture of the system. In this system, most of the services are running on the OpenRemote dashboard service, which is communicating with our Java WindPrediction API. The API is never directly used by the OR Users, only throughout multiple requests originating from the OR Dashboard service.

![System context diagram](https://user-images.githubusercontent.com/24568700/114037503-58072b00-9881-11eb-97b4-9ff20f92df5e.jpg)

### Container diagram
In this diagram we zoom into the functionality of the Prediction API. We can see that the Prediction API also contains modules, like the Turbine and data storage solution. 

![Container diagram](https://user-images.githubusercontent.com/24568700/114037500-576e9480-9881-11eb-9685-fe096769cadf.jpg)

### Component Diagram
In the component diagram we can see what the components in each container are. This diagram more accurately explains every container by showing all individual components. The explanation of the services are listed below:

## Turbine Installation
This is the installation of our [data gathering setup](https://github.com/OR-WindPredicition/WindPredictionAPI/wiki/Installation-of-the-wind-turbine). We can see that the Turbine installation consists of both the Turbine and the Cloud Controller. These are two unique pieces of the wind turbine, each having its own responsibility. Next to the turbine we have the REST server with the accompanied `weather` classes. These classes are used to process OpenWeatherMap data and merge its data with the turbine data.

## Prediction service
The prediction service is responsible for processing the data merged from the turbine installation, and use it to predict the future turbine output. These predictions are made in the `WindPredictionModel` class, which will contain the actual regression model. Underneath the prediction model we have the `PredictionTrainer` class, which is used to retrain the prediction model on past predictions. This will make the model able to learn from its past and adapt to region-specific traits. Next to this, we have the PredictionLogic, which controls the ai part of the service. 

![Component diagram](https://user-images.githubusercontent.com/24568700/114037493-563d6780-9881-11eb-830c-95aa45a867b2.jpg)

We chose to extract the machine learning calculations from the Java API itself, which was initially the place where we would do these calculations. The problem is that we do not know where this Java API will be executed; maybe the client wants to execute it on a low-capacity device, expecting it to work. Machine learning requires more processing capacity than such a device can provide, thus it is a viable solution to outsource that task to a more capable device.