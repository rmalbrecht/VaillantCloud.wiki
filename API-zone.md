# Request

GET https://api.vaillant-group.com/service-connected-control/end-user-app-api/v1/daq/faffff22-f273-4b59-b29f-4b433a059f3f/zones/0/?
startDate=2025-05-19T00%3A00%3A00%2B02%3A00&
endDate=2025-05-26T00%3A00%3A00%2B02%3A00&
resolution=DAY&
datatype=CURRENT_ROOM_TEMPERATURE

# Response

'''json

{
    "data": [
        {
            "timestamp": "2025-05-18T22:00:00Z",
            "value": 22.73
        },
        {
            "timestamp": "2025-05-19T22:00:00Z",
            "value": 23.23
        },
        {
            "timestamp": "2025-05-20T22:00:00Z",
            "value": 24.1
        },
        {
            "timestamp": "2025-05-21T22:00:00Z",
            "value": 24.16
        },
        {
            "timestamp": "2025-05-22T22:00:00Z",
            "value": 23.41
        },
        {
            "timestamp": "2025-05-23T22:00:00Z",
            "value": 23.16
        },
        {
            "timestamp": "2025-05-24T22:00:00Z",
            "value": 23.41
        }
    ],
    "datatype": "CURRENT_ROOM_TEMPERATURE",
    "endDate": "2025-05-26T00:00:00+02:00",
    "index": 0,
    "resolution": "DAY",
    "startDate": "2025-05-19T00:00:00+02:00"
}