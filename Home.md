# Tuya Protocol DPID Mappings

## DS01C / DS02(S)
|dpId | Function     | Values                |
|-----|--------------|-----------------------|
|0x01 | Dimmer on/off| 0/1                   |
|0x02 | Dimmer value | 0-1000                |
|0x03 | Dimmer Min.  | 10-1000               | 
|0x04 | Dimming type | 0,1,2 # Not used      |
|0x66 | Dimmer timer | 0-1000 # Not used     |

## DS03
|dpId | Function     | Values                |
|-----|--------------|-----------------------|
|0x01 | Fan on/off   | 0/1                   |
|0x03 | Fan speed    | 0,1,2,3               |
|0x09 | Dimmer on/off| 0/1                   |
|0x0a | Dimmer value | 0-1000                |
|0x65 | Fan Timer    | 0-1000 # Not used     |
|0x67 | Dimmer timer | 0-1000 # Not used     |
|0x6a | Dimmer Min.  | 10-1000               |

# Tuya Protocol Diagram
```
// Send                                          CMD LEN  dpID Type  Len  Value
// Turn light on:                         55aa00 06  0005 01   01    0001 01
// Turn light off:                        55aa00 06  0005 01   01    0001 00
// Send brightness value (190 = 400):     55aa00 06  0008 02   02    0004 00000190
// Send Heartbeat:                        55aa00 00  0000
// Set min brightness (0x64 = 100):       55aa00 06  0008 03   02    0004 00000064

// Recv (msg type at byte 5)              HEADER CMD D-LN dpID  Type  LEN     DATA
// Receive brightness value (12C = 300):  55AA03  07 0008 02    02   0004 0000012C
// Receive light ON:                      55AA03  07 0005 01    01   0001 01
// Receive light OFF:                     55AA03  07 0005 01    01   0001 00
// Receive heartbeat:                     55AA03  00 0001 01
// Receive WiFi Config/Reset              55AA03  05 0001 00
```