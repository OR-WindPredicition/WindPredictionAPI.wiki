
### System context diagram
The system context diagram gives us an insight into the overall architecture of the system.

![System context diagram](https://user-images.githubusercontent.com/24968079/109140363-cc1bc280-775c-11eb-8adb-991a0fe9d6d5.png)

We chose to extract the machine learning calculations from the Java API itself, which was initially the place where we would do these calculations. The problem is that we do not know where this Java API will be executed; maybe the client wants to execute it on a low-capacity device, expecting it to work. Machine learning requires more processing capacity than such a device can provide, thus it is a viable solution to outsource that task to a more capable device.