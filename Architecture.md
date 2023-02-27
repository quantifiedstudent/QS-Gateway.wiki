## Container diagram
![image](https://user-images.githubusercontent.com/76557818/221531980-f66e641a-cbbf-472d-8748-955c7e0d4a57.png)

## Router
The main entry point of the API servers, this component will handle routing to the different controllers and does not contain any logic beyond this.

## Third Party Controller
The third party controller handles data aggregation and access to the data stored in the data warehouse. Endpoints require authentication before being usable, to authenticate see “User Controller” below.

## Interface
For interfacing with the API, we chose the JSON data format. This allows us to easily parse the returned data into objects. Further, according to Microsoft Docs, “JSON is probably the most common data format for web APIs” (APA ref here: https://docs.microsoft.com/en-us/azure/architecture/best-practices/api-design) Making it easy for other developers to use and interact with the API, as the use of JSON is so commonplace in REST APIs.

## Data storage
The QS API will not store any data of itself, the only data storage will be data cached as described in 2.4.1. User preferences will be stored on the device and will not be centrally saved.

## Framework choice
The framework that has been chosen for the API is Apollo Server. 
“Apollo is a platform for building a unified super graph, a communication layer that helps you manage the flow of data between your application clients (such as web and native apps) and your backend services”.
https://www.apollographql.com/docs/, (Apollo Docs Home, n.d.)

The framework is able to retrieve data from an extensive list of data sources. Scales well both vertically and horizontally. Under the hood, the framework uses express. There is support for several [other frameworks](https://www.apollographql.com/docs/apollo-server/integrations/middleware/#all-supported-packages), including serverless options as well.

For the research that was conducted to make this decision can be found in the [Data Mediator Document](https://docs.google.com/document/u/0/d/1tpYuA7ayjZ-L3ijX95-B_2iUKWL2lcTwYDKBK816gEk/edit).



