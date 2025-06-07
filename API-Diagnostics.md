# Request
GET https://api.vaillant-group.com/service-connected-control/end-user-app-api/v1/systems/UUID4/tli

# Response

Here we find the article number (SKU) and the serial number for each device.

# Example

| article number | description                             | UUID                                 |
|----------------|-----------------------------------------|--------------------------------------|
| 0020260914     | sensoCOMFORT VRC 720                    |                                      |
| 0010021117     | Vaillant aroTHERM plus VWL              | fd7cdbac-fb9e-43d8-9e77-3d36665114f6 |
| 0020260962     | Internetmodul sensoNET VR 921           |                                      |
| 0010023609     | Vaillant Hydraulikstation VWZ           | 997d2d00-4758-4595-9009-b841c12d24be |
| 0020184843     | Vaillant VR 71 Mischer- und Solarmodule |                                      |

```json

[
    {
        "articleNumber": "0020260914",
        "codes": [],
        "serialNumber": "kcWgG7naPUeBph3lnppDRAZ2Ozjp"
    },
    {
        "articleNumber": "0010021117",
        "codes": [],
        "serialNumber": "pXkFH78vyO8tps1ExeMTyofV7Gek"
    },
    {
        "articleNumber": "0020260962",
        "codes": [],
        "serialNumber": "EMaITUTkZHTFmzdFZZCTlWOlMMXt"
    },
    {
        "articleNumber": "0010023609",
        "codes": [],
        "serialNumber": "UcpVDBb9kQczl9UnMDKCZLtQRMpl"
    },
    {
        "articleNumber": "0020184843",
        "codes": [],
        "serialNumber": "QpgK82nufSGA0C7VGyHkPGeSfV3i"
    }
]