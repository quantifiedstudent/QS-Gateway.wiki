## Context Diagram
The goal of the Context Diagram is to provide a starting point, showing how the system
interacts with the ‘outside world’
The students interact with the system. They access the QS system through the browser. The
QS system mostly retrieves data from external APIs. However, not all data can be fetched
from external APIs. Some data needs to be aggregated. Aggregating data allows for a
‘dumb’ front end and faster response times as we don’t need to fetch all the data, just the
valuable parts.

<img width="408" alt="image" src="https://user-images.githubusercontent.com/76557818/221536849-af4608b6-37dd-4d9c-88ce-b2dac8bf4df4.png">

## Container Diagram
The goal of the Container Diagram is to show the ‘Building blocks’ of the system and show
how they interact with each other.
The gateway is the center point of the system. All data flows through the gateway, which is
then altered (if needed) and forwarded to the required destination. The same goes for
retrieving data.
The QS API is the place where all aggregated data is stored. It also stores data that is not
available in the external APIs, like attendance data.

<img width="424" alt="image" src="https://user-images.githubusercontent.com/76557818/221536971-d48d1148-3fe4-4d30-a2ca-bd08f52af26b.png">

## Components Diagram Gateway
The goal of the components Diagram is to zoom in on the gateway and show how it is built
up internally. The gateway consists of 2 types of components; data sources and resolvers.
The Apollo server is a GraphQL Server. It groups all external data sources into a consistent
interface that any system can use.
Data sources consist of one or more resolvers. The resolver describes to the GraphQL
Client what types of data it can query.
A resolver is responsible for fetching the data from the external data source. This can be a
REST API, GraphQl API, or a database. Resolvers can also be nested into other resolvers if
a type of data needs more than 1 request.

<img width="442" alt="image" src="https://user-images.githubusercontent.com/76557818/221537141-f3dfe97c-6291-46b3-8231-d835cac7456a.png">

## Conclusion
After designing the c4 models, the team can come back to the models to see if what they are
designing/ realizing align with the rest of the application. As a first next step the advice is to
create a first prototype with the structure that is laid out in this document. When the first
prototype is ready, these designs should be revised to make sure everything works as
expected