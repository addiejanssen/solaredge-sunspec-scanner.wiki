Welcome to the solaredge-sunspec-scanner wiki!

### SE7K - 0003.2537 - no meters or batteries attached to it:

```
Connecting to server
 Connected to server

  The inverter is providing a SunSpec Map

   Reading Block at address [40002 (0x9c42)] for device [1]
    Block id     = [1]
    Block length = [65]
    Block type   = [Common - All SunSpec compliant devices must include this as the first model]
     Manufacturer:   [SolarEdge ]
     Model:          [SE7K]
     Options:        []
     Version:        [0003.2537]
     Serial Number:  [hidden]
     Device Address: [1]

   Reading Block at address [40069 (0x9c85)] for device [1]
    Block id     = [103]
    Block length = [50]
    Block type   = [Inverter (Three Phase) - Include this model for three phase inverter monitoring]

   Reading Block at address [40121 (0x9cb9)] for device [1]
    Block id     = [-1]
    Block length = [0]
    Block type   = [The End of the block list has been reached]

  End of Sunspec MAP

  Trying to probe for batteries

   Reading Battery at address [57600 (0xe100)] for device [1]
Received Exception('utf-8' codec can't decode byte 0xff in position 14: invalid start byte) while convert_from_registers
     Manufacturer:     []
     Model:            []
     Firmware Version: []
     Serial Number:    []
     Device id:        [15]
     Reserved:         [0]
     Next Address:     [57666 (0xe142)]

   Reading Battery at address [57856 (0xe200)] for device [1]
Received Exception('utf-8' codec can't decode byte 0xff in position 14: invalid start byte) while convert_from_registers
     Manufacturer:     []
     Model:            []
     Firmware Version: []
     Serial Number:    []
     Device id:        [14]
     Reserved:         [0]
     Next Address:     [57922 (0xe242)]

Disconnected from server
```
