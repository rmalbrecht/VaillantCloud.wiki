Here we find the supported eebus use cases.

# MPC

This is the current power consumption for each device. The devices are identified by the UUID.

MPC=monitor power consumption

## Request

GET https://api.vaillant-group.com/service-connected-control/end-user-app-api/v1/systems/UUID4/tli

## Response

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
```

# LPC

Queries if the eebus use case limited power consumption is active.

## Request

GET https://api.vaillant-group.com/service-connected-control/end-user-app-api/v1/hem/UUID4/lpc


## Response

```json
{
    "limited": false
}
```