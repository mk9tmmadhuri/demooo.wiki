
                                                             ICP--10
                                                                                                                                      ICP Team-40

                                                                                                                      partner name: Hari Sagar Velugula
         

In this ICP, we are working on some java elements and also understanding the crucial aspects of android such as fetching JSON data from API's etc.

**OBJECTIVE**

The objective of the task is to display the recent earthquake information. We have 2 tasks in this ICP. In first task, in the main activity there should be a list of earthquakes with some information such as place, date and time.

In the second task, the user must be redirected to USGS webpage.

**Steps involved in this ICP:**

Create an app in the Android Studio named earthquake by displaying recent earthquake information.

It has 2 steps mainly:

      1. Main activity should display a list of information about earthquakes.

      2.  When the user clicks the specified earthquake. It must be redirected to the webpage of USGS, with more information about the specific earthquake.
 
In order to accomplish the task we need to use the API. API is an software intermediary which allows two applications to have an interaction with each 
other.
   
The API we used for this task is: **https://earthquake.usgs.gov/fdsnws/event/1/1**  to fetch the information when the user wants to get an additional 
information.

Relevant code work is as follows:

* TODO 4:  Firstly, create a new intent to view the earthquake URL. Send the new intent to launch a new activity.

 ![](https://github.com/mk9tmmadhuri/demooo/blob/main/mob%20ICP%2010/images/todo%202.PNG)


* TODO 1: Create a URL from the requestURL string and make a GET request to it.

![](https://github.com/mk9tmmadhuri/demooo/blob/main/mob%20ICP%2010/images/todo%203.PNG)

* TODO 2: Read from the URL connection and store it as a string(It is a JSON response).

![](https://github.com/mk9tmmadhuri/demooo/blob/main/mob%20ICP%2010/images/todo%201.PNG)

* TODO 3: Parse the JSON Response string obtained in TODO step 2 into JSON object which we can extract the values of "mag", "place", time", and "URL" for every earthquake and create corresponding earthquake objects. Add those earthquake objects to list(earthquakes) and return it.

In this **ListView** is a view which groups many elements and display them in a vertical scrollable list. We can directly insert them using an adapter which pulls content from the source .

![](https://github.com/mk9tmmadhuri/demooo/blob/main/mob%20ICP%2010/images/todo%2033.PNG)

* TODO 5 : Set the permission for internet while using API.

![](https://github.com/mk9tmmadhuri/demooo/blob/main/mob%20ICP%2010/images/todo%205.PNG)

The Output of the tasks is as shown below:

* Task 1:

![](https://github.com/mk9tmmadhuri/demooo/blob/main/mob%20ICP%2010/images/op1.PNG)


* Task 2:

![](https://github.com/mk9tmmadhuri/demooo/blob/main/mob%20ICP%2010/images/op%202.PNG)



The overview of ICP is:

we have learned android development with JSON data from API's, parsing JSON data, and used list view.

Programming elements:

* ListView.

* Adapter.

* RESTful Services (API).

* Multi-Threading.

The source code GitHub Repository:
* https://github.com/mk9tmmadhuri/demooo/tree/main/mob%20ICP%2010

The video description of this ICP:
* 