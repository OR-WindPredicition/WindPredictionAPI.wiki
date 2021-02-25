# What is the approach?

Due to the postponement of the turbine installation, we need to think of alternatives and temporary solutions on how to obtain data. One of these solutions is the application of an anemometer. This anemometer will simulate the wind turbine with the help of a conversion chart. The anemometer will measure the speed and calculates the power that a wind turbine would have given off at that speed if it was standing there. 

## Flowchart

The flowchart of the data gathering using the anemometer can be found [here](https://i.imgur.com/udJSeqO.png), the summarized version is written below

1. Measure wind speed every `x` minutes
2. Convert wind speed to 'hypothetically generated energy' 
3. Request OpenWeather data
4. Merge required OpenWeather data to the value calculated at step 2
5. Append the merged data to the dataset

![diagram](https://user-images.githubusercontent.com/24568700/109140448-e5247380-775c-11eb-8987-cdd53c788569.png)
