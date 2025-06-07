# Request

GET https://api.vaillant-group.com/service-connected-control/end-user-app-api/v1/systems/UUID4/tli

# Response

Here we find the current power consumption for each device.

# Example

```json

{
    "devices": [
        {
            "currentPower": 3,
            "deviceId": "997d2d00-4758-4595-9009-b841c12d24be"
        },
        {
            "currentPower": 6,
            "deviceId": "fd7cdbac-fb9e-43d8-9e77-3d36665114f6 "
        }
    ]
}