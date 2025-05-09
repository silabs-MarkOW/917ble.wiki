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