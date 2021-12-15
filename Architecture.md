The service mensa holds and provides the data for searching and finding meals and allows the rating of meals. In this section are the
- Internal data structure
- General architecture
described.
# Internal data structure
## Overview
The data structure is shown without the depending data that are provided by the Services Campus and Persons. The _unit_ is the main component and allows an is related to a location. The locations means a physical location e.g. an address or a GPS coordinate.
The _meal plan_ holds a list of _meals_ that are served on a specific day. Each _meal_ contains the required data that are important to know for any _perspon_.
The rating is an additional function for sharing your personal impression of this food.
![data structure - overview](https://github.com/fh-erfurt/WS2021_Java_Team_0_Service_8_mensa/blob/master/doc/diagrams/data_structure.png)
## Attributes in detail
What attributes are available and where are they located? See the following image ;)
![data structure - details](https://github.com/fh-erfurt/WS2021_Java_Team_0_Service_8_mensa/blob/master/doc/diagrams/data_structure_uml.png)
# General architecture
The service __mensa__ is structured as a 3-tier layered application. These layers are
- Presentation
- Business
- Persistence
That's enough for small services. The first tier (presentation) is the interface for others to access the data and functionality.
![Architecture](https://github.com/fh-erfurt/WS2021_Java_Team_0_Service_8_mensa/blob/master/doc/diagrams/3-tier-architecture.png)
**Presentation**
This layer is the interface for using clients and expose the data and functionality.
**Business**
This layer contains all components that include the logic that is implemented for data manipulation and data preparation/mapping.
**Persistence**
This layer represents the access layer to the stored data.