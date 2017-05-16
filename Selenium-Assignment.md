## What is Selenium？

Selenium Python bindings provides a simple API to write functional/acceptance tests using Selenium WebDriver. Through Selenium Python API you can access all functionalities of Selenium WebDriver in an intuitive way.
Selenium Python bindings provide a convenient API to access Selenium WebDrivers like Firefox, Ie, Chrome, Remote etc. The current supported Python versions are 2.7, 3.5 and above.
Why do we need to use selenium?

CAM2 is a project which relies on the network cameras. In order to get images from them, we need to find cameras and add them into our database. The information we need is the country, city and GPS information. We are dealing with thousands of cameras and of course we can get these information manually but obviously it is not an efficient way. With Selenium, we can easily store these information into a file. It works on almost every website and you can extract any information from the website easily.


How to install selenium?

``` 
pip install selenium
```

Read [Getting Started With Selenium](http://selenium-python.readthedocs.io/getting-started.html)



## Selenium problem:

1. Open [this link](http://www.earthcam.com/usa/newyork/timessquare/?cam=tsrobo1), you will see a live video stream at Times Square. 

![1-timessquare](https://cloud.githubusercontent.com/assets/9061978/26108721/5864bc70-3a1b-11e7-81e3-0133afc90128.jpg)

2. Scroll down and you can find a map indicates the location of this camera.

![2-map](https://cloud.githubusercontent.com/assets/9061978/26108720/585932f6-3a1b-11e7-8317-d88f3cfa3b96.jpg)

3. Right click on the map and select ‘inspect element’

![3-mapinspect](https://cloud.githubusercontent.com/assets/9061978/26108724/594fb0c2-3a1b-11e7-8865-22aebcb8aa91.jpg)

4. You will find the GPS information of this camera in the red box area.

![4-camerainspect](https://cloud.githubusercontent.com/assets/9061978/26108719/5847c41c-3a1b-11e7-8bd6-46be52801b86.jpg)


## Assignment:

a) Read the [Selenium wiki page](https://github.com/PurdueCAM2Project/CAM2RetrieveData/wiki/Parsing-Example-2) first.

b) Use Selenium to find this GPS information and store it into an external file called GPS_info.txt