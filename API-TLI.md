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

# Example

`{`
    `"configuration": {`
        `"circuits": [`
            `{`
                `"coolingFlowTemperatureMinimumSetpoint": 20.0,`
                `"epsilon": 2.0,`
                `"heatDemandLimitedByOutsideTemperature": 17.0,`
                `"heatingCircuitFlowSetpointExcessOffset": 0.0,`
                `"heatingCurve": 0.25,`
                `"heatingFlowTemperatureMaximumSetpoint": 35.0,`
                `"heatingFlowTemperatureMinimumSetpoint": 25.0,`
                `"index": 0,`
                `"minimumOutsideTemperatureCooling": 4.0,`
                `"roomTemperatureControlMode": "SWITCH_ON",`
                `"setBackModeEnabled": false`
            `}`
        `],`
        `"dhw": [`
            `{`
                `"holidayEndDateTime": "2014-12-31T23:00:00Z",`
                `"holidayStartDateTime": "2014-12-31T23:00:00Z",`
                `"index": 255,`
                `"operationModeDhw": "TIME_CONTROLLED",`
                `"tappingSetpoint": 70.0,`
                `"timeProgramCirculationPump": {`
                    `"friday": [],`
                    `"metaInfo": {`
                        `"maxSlotsPerDay": 3,`
                        `"minSlotsPerDay": 0,`
                        `"setpointRequiredPerSlot": false`
                    `},`
                    `"monday": [],`
                    `"saturday": [],`
                    `"sunday": [],`
                    `"thursday": [],`
                    `"tuesday": [],`
                    `"wednesday": []`
                `},`
                `"timeProgramDhw": {`
                    `"friday": [`
                        `{`
                            `"endTime": 450,`
                            `"startTime": 330`
                        `},`
                        `{`
                            `"endTime": 1020,`
                            `"startTime": 930`
                        `}`
                    `],`
                    `"metaInfo": {`
                        `"maxSlotsPerDay": 3,`
                        `"minSlotsPerDay": 0,`
                        `"setpointRequiredPerSlot": false`
                    `},`
                    `"monday": [`
                        `{`
                            `"endTime": 1020,`
                            `"startTime": 930`
                        `}`
                    `],`
                    `"saturday": [`
                        `{`
                            `"endTime": 450,`
                            `"startTime": 330`
                        `},`
                        `{`
                            `"endTime": 1020,`
                            `"startTime": 930`
                        `}`
                    `],`
                    `"sunday": [`
                        `{`
                            `"endTime": 450,`
                            `"startTime": 330`
                        `},`
                        `{`
                            `"endTime": 1020,`
                            `"startTime": 930`
                        `}`
                    `],`
                    `"thursday": [`
                        `{`
                            `"endTime": 450,`
                            `"startTime": 330`
                        `},`
                        `{`
                            `"endTime": 1020,`
                            `"startTime": 930`
                        `}`
                    `],`
                    `"tuesday": [`
                        `{`
                            `"endTime": 450,`
                            `"startTime": 330`
                        `},`
                        `{`
                            `"endTime": 1020,`
                            `"startTime": 930`
                        `}`
                    `],`
                    `"wednesday": [`
                        `{`
                            `"endTime": 450,`
                            `"startTime": 330`
                        `},`
                        `{`
                            `"endTime": 1020,`
                            `"startTime": 930`
                        `}`
                    `]`
                `}`
            `}`
        `],`
        `"system": {`
            `"adaptiveHeatingCurve": false,`
            `"alternativePoint": -21.0,`
            `"automaticCoolingOnOff": true,`
            `"continuousHeatingRoomSetpoint": 20.0,`
            `"continuousHeatingStartSetpoint": -26.0,`
            `"coolingStartTemperature": 15.0,`
            `"dhwBivalencePoint": 3.0,`
            `"dhwFlowSetpointOffset": 20.0,`
            `"dhwHysteresis": 6.0,`
            `"dhwMaximumLoadingTime": 15,`
            `"dhwMaximumTemperature": 80.0,`
            `"heatingCircuitBivalencePoint": -11.0,`
            `"hybridControlStrategy": "BIVALENCE_POINT",`
            `"manualCoolingEndDate": "2018-12-31T23:00:00Z",`
            `"manualCoolingStartDate": "2018-12-31T23:00:00Z",`
            `"maxFlowSetpointHpError": 20.0,`
            `"maximumPreheatingTime": 0,`
            `"paralellTankLoadingAllowed": false`
        `},`
        `"ventilation": [],`
        `"zones": [`
            `{`
                `"cooling": {`
                    `"manualModeSetpointCooling": 21.0,`
                    `"operationModeCooling": "OFF",`
                    `"setpointCooling": 21.0,`
                    `"timeProgramCooling": {`
                        `"friday": [],`
                        `"metaInfo": {`
                            `"maxSlotsPerDay": 12,`
                            `"minSlotsPerDay": 0,`
                            `"setpointRequiredPerSlot": false`
                        `},`
                        `"monday": [],`
                        `"saturday": [],`
                        `"sunday": [],`
                        `"thursday": [],`
                        `"tuesday": [],`
                        `"wednesday": []`
                    `}`
                `},`
                `"general": {`
                    `"holidayEndDateTime": "2014-12-31T23:00:00Z",`
                    `"holidaySetpoint": 15.0,`
                    `"holidayStartDateTime": "2014-12-31T23:00:00Z",`
                    `"name": "Sommer"`
                `},`
                `"heating": {`
                    `"manualModeSetpointHeating": 20.0,`
                    `"operationModeHeating": "OFF",`
                    `"setBackTemperature": 20.0,`
                    `"timeProgramHeating": {`
                        `"friday": [`
                            `{`
                                `"endTime": 1440,`
                                `"setpoint": 20.0,`
                                `"startTime": 0`
                            `}`
                        `],`
                        `"metaInfo": {`
                            `"maxSlotsPerDay": 12,`
                            `"minSlotsPerDay": 0,`
                            `"setpointRequiredPerSlot": true`
                        `},`
                        `"monday": [`
                            `{`
                                `"endTime": 1440,`
                                `"setpoint": 20.0,`
                                `"startTime": 0`
                            `}`
                        `],`
                        `"saturday": [`
                            `{`
                                `"endTime": 1440,`
                                `"setpoint": 20.0,`
                                `"startTime": 0`
                            `}`
                        `],`
                        `"sunday": [`
                            `{`
                                `"endTime": 1440,`
                                `"setpoint": 20.0,`
                                `"startTime": 0`
                            `}`
                        `],`
                        `"thursday": [`
                            `{`
                                `"endTime": 1440,`
                                `"setpoint": 20.0,`
                                `"startTime": 0`
                            `}`
                        `],`
                        `"tuesday": [`
                            `{`
                                `"endTime": 1440,`
                                `"setpoint": 20.0,`
                                `"startTime": 0`
                            `}`
                        `],`
                        `"wednesday": [`
                            `{`
                                `"endTime": 1440,`
                                `"setpoint": 20.0,`
                                `"startTime": 0`
                            `}`
                        `]`
                    `}`
                `},`
                `"index": 0`
            `}`
        `]`
    `},`
    `"properties": {`
        `"circuits": [`
            `{`
                `"heatingCircuitType": "DIRECT_HEATING_CIRCUIT",`
                `"index": 0,`
                `"isCoolingAllowed": true,`
                `"mixerCircuitTypeExternal": "HEATING"`
            `}`
        `],`
        `"dhw": [`
            `{`
                `"index": 255,`
                `"maxSetpoint": 70.0,`
                `"minSetpoint": 35.0`
            `}`
        `],`
        `"system": {`
            `"backupHeaterAllowedFor": "DHW_AND_HEATING",`
            `"backupHeaterType": "CONDENSING",`
            `"controllerType": "VRC720",`
            `"dhwHysteresisMaximum": 20.0,`
            `"dhwHysteresisMinimum": 3.0,`
            `"energyProvidePowerCutBehavior": "DISABLE_HEATPUMP_AND_BACKUP_HEATER",`
            `"externalEnergyManagementActivation": false,`
            `"isLegionallaProtectionActivated": "TUESDAY",`
            `"moduleConfigurationVR71": 3,`
            `"smartPhotovoltaicBufferOffset": 15.0,`
            `"systemScheme": 11,`
            `"temporaryAllowBackupHeater": "DISABLED"`
        `},`
        `"ventilation": [],`
        `"zones": [`
            `{`
                `"associatedCircuitIndex": 0,`
                `"index": 0,`
                `"isActive": true,`
                `"isCoolingAllowed": true,`
                `"zoneBinding": "CENTRAL_CONTROL"`
            `}`
        `]`
    `},`
    `"state": {`
        `"circuits": [`
            `{`
                `"calculatedEnergyManagerState": "HEATING_STANDBY",`
                `"circuitState": "STANDBY",`
                `"currentCircuitFlowTemperature": 29.5,`
                `"heatingCircuitFlowSetpoint": 0.0,`
                `"index": 0`
            `}`
        `],`
        `"dhw": [`
            `{`
                `"currentDhwTemperature": 49.9375,`
                `"currentSpecialFunction": "REGULAR",`
                `"index": 255`
            `}`
        `],`
        `"system": {`
            `"energyManagerState": "STANDBY",`
            `"outdoorTemperature": 14.6875,`
            `"outdoorTemperatureAverage24h": 15.839844,`
            `"systemOff": false,`
            `"systemWaterPressure": 1.6`
        `},`
        `"ventilation": [],`
        `"zones": [`
            `{`
                `"currentRoomHumidity": 47.0,`
                `"currentRoomTemperature": 24.2875,`
                `"currentSpecialFunction": "NONE",`
                `"desiredRoomTemperatureSetpoint": 0.0,`
                `"desiredRoomTemperatureSetpointCooling": 0.0,`
                `"desiredRoomTemperatureSetpointHeating": 0.0,`
                `"index": 0,`
                `"isManualCoolingActive": false,`
                `"quickVetoEndDateTime": "1969-12-31T23:00:00Z",`
                `"quickVetoStartDateTime": "1969-12-31T23:00:00Z"`
            `}`
        `]`
    `}`
`}`