# Context
Our project aims to preserve nature and biodiversity, and after considering several solutions, our group decided to install a water replenishment point for birds. This will create a gathering place for local birds, promoting biodiversity and natural beauty in the region. Additionally, this initiative supports bird health and survival by providing a vital water source, especially in arid or water-scarce areas. We recognized that birds often have difficulty finding water, and while some people put water bowls in their gardens, these can be difficult to maintain. To address this issue, we will create a web-based application to monitor these water bowls and work with a pump refill system from a larger tank to automatically refill the bowls when they are empty.

# Project description
The project has several tools at our disposal, including a LoraWAN network that allows us to manage various sensors. The temperature sensor is used to verify if the water is not frozen and to alert the owner in extreme cases. The float sensor triggers the water refill by the water pump and will be displayed on the app if the water is not refilled automatically. Finally, we also considered the possibility of the bowl being knocked over by a bird or other animal. In that case, a tilt sensor will notify the owner via the app.

As part of our project, we've developed a web page that allows the user to manage the prototype from a distance. With this feature, the user can easily visualize all the data collected by the sensors, such as the water level, temperature, and bowl tilt.

# Future improvements
In the future, we plan to improve the project by adding a second float sensor that will alert the user when the water level in the reservoir is low. We also aim to enhance the alert system, particularly for battery and bowl tilt notifications, to provide more detailed information to the user. These updates will further enhance the functionality of our system and contribute to better supporting the needs of local birds and biodiversity

# Technical part
Our project makes use of a range of cutting-edge technologies to ensure that our water replenishment system for birds is as effective and efficient as possible. These technologies include LoraWAN, Arduino, and TTN cloud, which work together to manage various sensors, including a temperature sensor, float sensor, pump,and tilt sensor.

In addition, we have also utilized software tools such as Flask and Python to create a custom web application that enables users to remotely monitor and manage the system. To create the user interface, we employed a range of web development technologies, including HTML, CSS, and JavaScript.

# Group work
For this project, we were able to bring together our skills in development and electronics. We divided the work into several parts: electronics, including component connection and soldering, front-end development using HTML/CSS, back-end development using Python and Flask, and Arduino programming.