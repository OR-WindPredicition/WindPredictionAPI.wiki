# Target approach
In order to create this prediction model, we need a realistic dataset with wind data that is local to Eindhoven. After discussing the creation of a dataset with OpenRemote, we came to the conclusion that we can install a wind turbine in Eindhoven and create our own wind turbine. We will monitor the generated power from this wind turbine and use it in the creation of our dataset. 

The goal to do so was as follows: 

1. Measure the generated power from the wind turbine every `x` minutes
2. Request the OpenWeatherMap data and filter out the required params
3. Merge the filtered data with the generated power 
4. Add merged data to a dataset

# Covid-19 situation
The problem we are currently facing with this approach is that the installation of a wind turbine will have to wait until the current Covid-19 measures are lessened. Since we have to wait for these measurements to be lifted or lessened, we cannot use the wind turbine right now to create our dataset. Instead, we have opted for an alternative method: simulation of the wind turbine using an anemometer. 

The anemometer is a small device commonly found on weather stations and is used to measure wind speed. This small device can easily be installed at home and can be used to mimic the wind turbine. When used in this setup, we can already start to measure data without having the actual wind turbine installed. 

The details of this can be found on the wiki page covering the [temporary solution](https://github.com/OR-WindPredicition/WindPredictionAPI/wiki/Gathering-data---Temporary-solution)

## Flowchart

The flowchart of the data gathering using the anemometer can be found [here](https://i.imgur.com/udJSeqO.png), the summarized version is written below

1. Measure wind speed every `x` minutes
2. Convert wind speed to 'hypothetically generated energy' 
3. Request OpenWeather data
4. Merge required OpenWeather data to the value calculated at step 2
5. Append the merged data to the dataset

![diagram](https://user-images.githubusercontent.com/24568700/109140448-e5247380-775c-11eb-8987-cdd53c788569.png)

