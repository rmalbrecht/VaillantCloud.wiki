# Request
```json
GET https://api.vaillant-group.com/service-connected-control/end-user-app-api/v1/emf/v2/faffff22-f273-4b59-b29f-4b433a059f3f/devices/fd7cdbac-fb9e-43d8-9e77-3d36665114f6/buckets?
* resolution=HOUR&
* operationMode=HEATING&
* energyType=EARNED_ENVIRONMENT_ENERGY&
* startDate=2025-05-25T00%3A00%3A00%2B02%3A00&
* endDate=2025-05-26T00%3A59%3A59.999%2B02%3A00

Requests from heating installation faffff22-f273-4b59-b29f-4b433a059f3f and device fd7cdbac-fb9e-43d8-9e77-3d36665114f6 the energy data for the given timeframe.

ENUM operationMode
* HEATING
* DOMESTIC_HOT_WATER
* COOLING

ENUM energyType
* CONSUMED_ELECTRICAL_ENERGY
* EARNED_ENVIRONMENT_ENERGY
* HEAT_GENERATED


# Response

```json

{
    "data": [
        {
            "endDate": "2025-05-25T01:00:00+02:00",
            "startDate": "2025-05-25T00:00:00+02:00",
            "value": 0.0
        },
        {
            "endDate": "2025-05-25T02:00:00+02:00",
            "startDate": "2025-05-25T01:00:00+02:00",
            "value": 0.0
        },
        {
            "endDate": "2025-05-25T03:00:00+02:00",
            "startDate": "2025-05-25T02:00:00+02:00",
            "value": 0.0
        },
        {
            "endDate": "2025-05-25T04:00:00+02:00",
            "startDate": "2025-05-25T03:00:00+02:00",
            "value": 0.0
        },
        {
            "endDate": "2025-05-25T05:00:00+02:00",
            "startDate": "2025-05-25T04:00:00+02:00",
            "value": 0.0
        },
        {
            "endDate": "2025-05-25T06:00:00+02:00",
            "startDate": "2025-05-25T05:00:00+02:00",
            "value": 0.0
        },
        {
            "endDate": "2025-05-25T07:00:00+02:00",
            "startDate": "2025-05-25T06:00:00+02:00",
            "value": 0.0
        },
        {
            "endDate": "2025-05-25T08:00:00+02:00",
            "startDate": "2025-05-25T07:00:00+02:00",
            "value": 0.0
        },
        {
            "endDate": "2025-05-25T09:00:00+02:00",
            "startDate": "2025-05-25T08:00:00+02:00",
            "value": 0.0
        },
        {
            "endDate": "2025-05-25T10:00:00+02:00",
            "startDate": "2025-05-25T09:00:00+02:00",
            "value": 0.0
        },
        {
            "endDate": "2025-05-25T11:00:00+02:00",
            "startDate": "2025-05-25T10:00:00+02:00",
            "value": 0.0
        },
        {
            "endDate": "2025-05-25T12:00:00+02:00",
            "startDate": "2025-05-25T11:00:00+02:00",
            "value": 0.0
        },
        {
            "endDate": "2025-05-25T13:00:00+02:00",
            "startDate": "2025-05-25T12:00:00+02:00",
            "value": 1.5700197238658775
        },
        {
            "endDate": "2025-05-25T14:00:00+02:00",
            "startDate": "2025-05-25T13:00:00+02:00",
            "value": 0.42941673710904477
        },
        {
            "endDate": "2025-05-25T15:00:00+02:00",
            "startDate": "2025-05-25T14:00:00+02:00",
            "value": 0.0
        },
        {
            "endDate": "2025-05-25T16:00:00+02:00",
            "startDate": "2025-05-25T15:00:00+02:00",
            "value": 0.0
        },
        {
            "endDate": "2025-05-25T17:00:00+02:00",
            "startDate": "2025-05-25T16:00:00+02:00",
            "value": 0.0
        },
        {
            "endDate": "2025-05-25T18:00:00+02:00",
            "startDate": "2025-05-25T17:00:00+02:00",
            "value": 0.0
        },
        {
            "endDate": "2025-05-25T19:00:00+02:00",
            "startDate": "2025-05-25T18:00:00+02:00",
            "value": 0.0
        },
        {
            "endDate": "2025-05-25T20:00:00+02:00",
            "startDate": "2025-05-25T19:00:00+02:00",
            "value": 0.0
        },
        {
            "endDate": "2025-05-25T21:00:00+02:00",
            "startDate": "2025-05-25T20:00:00+02:00",
            "value": 0.0
        },
        {
            "endDate": "2025-05-25T22:00:00+02:00",
            "startDate": "2025-05-25T21:00:00+02:00",
            "value": 0.0
        },
        {
            "endDate": "2025-05-25T23:00:00+02:00",
            "startDate": "2025-05-25T22:00:00+02:00",
            "value": 0.0
        },
        {
            "endDate": "2025-05-26T00:00:00+02:00",
            "startDate": "2025-05-25T23:00:00+02:00",
            "value": 0.0
        },
        {
            "endDate": "2025-05-26T01:00:00+02:00",
            "startDate": "2025-05-26T00:00:00+02:00",
            "value": 0.0
        }
    ],
    "endDate": "2025-05-26T00:59:59.999+02:00",
    "energyType": "EARNED_ENVIRONMENT_ENERGY",
    "operationMode": "HEATING",
    "resolution": "HOUR",
    "startDate": "2025-05-25T00:00:00+02:00",
    "totalConsumption": 1.9994364609749222
}