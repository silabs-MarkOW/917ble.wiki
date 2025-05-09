# 917 as Peripheral
## Initiating Bonding/Pairing From Central
This will generate event deceptively named RSI_BLE_EVENT_SMP_RESPONSE:
[<pre>
typedef struct rsi_bt_event_smp_resp_s {
  uint8_t dev_addr[6];
  uint8_t io_cap;
  uint8_t oob_data;
  uint8_t auth_req;
  uint8_t min_req_key_size;
  uint8_t ini_key_distrb;
  uint8_t resp_key_distrb;
} rsi_bt_event_smp_resp_t;
</pre>](https://docs.silabs.com/d/wiseconnect-api-reference-guide-ble/3.4.1/rsi-bt-event-smp-resp-s)
