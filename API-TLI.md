# Request
GET https://api.vaillant-group.com/service-connected-control/end-user-app-api/v1/systems/UUID4/tli

# Response

TLI has a basic structure of

1. configuration 
* circuits
* dhw
* system
* ventilation
* zones

2. properties 
* circuits
* dhw
* system
* ventilation
* zones

3. state 
* circuits
* dhw
* system
* ventilation
* zones

Configuration contains user editable configuration like heating curve, ....
Property contains configuration (Fachhandwerkereben) which is usually not accessible for the end customer.
State contains the current overall state of the heating system.

