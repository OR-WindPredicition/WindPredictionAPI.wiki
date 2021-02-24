# Welcome
Welcome to the OpenRemote Wind Power Prediction repository! This project is about creating a new module for the OpenRemote IoT dashboard, specifically, the wind power prediction module!

To get more insight into this project, please read the documents in the sidebar. 

# What is this project about?
A handful of wind turbines will be installed on the rooftops of Strijp-S, to which OpenRemote will get access. The reason OpenRemote wants access to these wind turbines is that they will be able to develop a 'smart' IoT solution that can be applied to the OR dashboard. This IoT solution will predict the wind power that these turbines will generate for the coming 5-7 days. We will do so by incorporating a linear regression model, combined with the Java-based library for ML called [Tribuo](https://github.com/oracle/tribuo). 