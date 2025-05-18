# 917 as Peripheral
## Initiating Bonding/Pairing From Central
This will generate event deceptively named RSI_BLE_EVENT_SMP_RESPONSE:
<pre>
typedef struct rsi_bt_event_smp_resp_s {
  uint8_t dev_addr[6];
  uint8_t io_cap;
  uint8_t oob_data;
  uint8_t auth_req;
  uint8_t min_req_key_size;
  uint8_t ini_key_distrb;
  uint8_t resp_key_distrb;
} rsi_bt_event_smp_resp_t;
</pre>
Missing from [documentation](https://docs.silabs.com/d/wiseconnect-api-reference-guide-ble/3.4.1/rsi-bt-event-smp-resp-s): auth_req bits 0:1 are bonding flags.
### io_cap
Value | Description
------|------------
0x00 | DisplayOnly
0x01 | DisplayYesNo
0x02 | KeyboardOnly
0x03 | NoInputNoOutput
0x04 | KeyboardDisplay
0x05 to 0xFF | Reserved for future use
### oob_data
Value | Description
------|------------
0x00 | OOB Authentication data not present
0x01 | OOB Authentication data from remote device present
0x02 to 0xFF | Reserved for future use

### auth_req
| Bits: | 0&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1     | 2    | 3  | 4        | 5   | 6&nbsp;&nbsp;&nbsp;&nbsp;7 
|-------|---------------|------|----|----------|-----|-----
|       | Bonding Flags | MITM | SC | Keypress | CT2 | RFU

|Bonding Flags|Bonding Type|
|-------------|------------|
| 0 | No bonding |
| 1 | Bonding |
| 2 - 3 | RFU |

|MITM|Requirement|
|----|-----------|
| 0 | None |
| 1 | Central is requiring MITM |

| SC | Secure Connections |
|----|--------------------|
| 0 | Not supported |
| 1 | Supported |

| Keypress | Keypress Protocol | All other protocol |
|----------|-------------|--------------------------|
| 0 | Keypress not supported | Ignored |
| 1 | Keypress supported | Ignored |

| CT2 | h7 function |
|-----|-------------|
| 0 | Not supported |
| 1 | Supported |

### min_req_key_size
This appears to be misnamed.  Core 6, Vol 3, Part H, 3.5.1 Pairing Request indicateds this field is Maximum Encryption Key Size.
| min_req_key_size | Value |
|------------------|-------|
| 7 to 16 | Maximum Key size, in octets, supported |
| other values | RFU |

### ini_key_distrb and resp_key_distrb
The describe Initiator Key Distribution / Generation and Responder Key Distribution / Generation.
| Bits | 0 | 1 | 2 | 3 | 4 &nbsp;&nbsp; 5 &nbsp;&nbsp; 6 &nbsp;&nbsp; 7 |
|------|---|---|---|---|------------------------------------------------|
|      | EncKey | IdKey | SignKey | LinkKey |       RFU                 |

EncKey | Legacy Pairing | Secure Connections 
-------|----------------|-------------------
0      | LTK, EDIV and Rand not distributed | Ignored
1      | LTK distributed via Encryption Information command followed by EDIV and Rand using the Central Identification command | Ignored

IdKey | IRK | Address (public device or static random)
------|-----|-----------------------------------------
0     | Not distributed | Not distributed
1     | Identity Information command | Identity Address Information

SignKey | CSRK
--------|-----
0       | Not distributed
1       | Signing Information command

LinkKey | SMP running on LE transport | SMP running on BR/EDR
--------|------------------------------|---------------------
0       | LinkKey not derived from LTK | RFU
1       | LinkKey may be derived from LTK | RFU

This event must be answered with [rsi_ble_smp_pair_response](https://docs.silabs.com/wiseconnect/latest/wiseconnect-api-reference-guide-ble/rsi-ble-apis-h#rsi-ble-smp-pair-response) within SMP Timeout.
