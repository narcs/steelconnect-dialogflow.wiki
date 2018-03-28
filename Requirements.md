Here we will document the requirements of our extension/rewrite of this application.


## Dialogflow webhook basics
- Serve a webserver that can accept POST requests from Dialogflow.
- Parse Dialogflow JSON requests.

I believe the current application uses Dialogflow v1 webhook API. We should consider using the v2 API.


## SteelConnect REST API
- The SteelConnect API integration should be implemented as a self-contained module (it should not be tightly integrated into the application).

The module should have the following functionality:

Given an organisation ID:
- List sites
- List WANs
- List zones
- List nodes(?)
- Create site
- Create appliance
- Create WAN
- Create uplink
- Delete sites
- Delete WANs
- Delete zones
- Delete nodes(?)


## Basic Integration
Commands such as "Create a <site-type> in <location>", "Show me all sites", "Create a WAN called <wan-name>", "Create an uplink from <site-name> to <wan-name>", etc. should invoke the respective SteelConnect API call.


## Advanced Integration
### Ideas
Stuff with context? eg. You create a site, then you can do other things with that site without mentioning it again:

User: Create a WAN called Global
User: Create a site in Melbourne, Australia
SteelConnect Bot: Created a site "Site-Melbourne" in Melbourne, Australia.
User: Link that site to Global
SCB: Created an uplink from Site-Melbourne to Global.

---