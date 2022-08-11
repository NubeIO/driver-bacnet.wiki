

```
- Read AI instance object name
- ai_max: 2

$ BACNET_IFACE=eth1 BACNET_IP_PORT=47809 ./bin/bacrp 1234 0 0 77 --mac 10.104.0.11:47808
"ANALOG INPUT 0"

$ BACNET_IFACE=eth1 BACNET_IP_PORT=47809 ./bin/bacrp 1234 0 1 77 --mac 10.104.0.11:47808
"ANALOG INPUT 1"

$ BACNET_IFACE=eth1 BACNET_IP_PORT=47809 ./bin/bacrp 1234 0 2 77 --mac 10.104.0.11:47808
BACnet Error: object: unknown-object


- Write AI instance object name
- ai_max: 2

$ BACNET_IFACE=eth1 BACNET_IP_PORT=47809  ./bin/bacwp 1234 0 0 77 0 -1 7 "AI instance-0" D 10.104.0.11:47808
WriteProperty Acknowledged!

$ BACNET_IFACE=eth1 BACNET_IP_PORT=47809 ./bin/bacrp 1234 0 0 77 --mac 10.104.0.11:47808
"AI instance-0"

$ BACNET_IFACE=eth1 BACNET_IP_PORT=47809  ./bin/bacwp 1234 0 1 77 0 -1 7 "AI instance-1" D 10.104.0.11:47808
WriteProperty Acknowledged!

$ BACNET_IFACE=eth1 BACNET_IP_PORT=47809 ./bin/bacrp 1234 0 1 77 --mac 10.104.0.11:47808
"AI instance-1"

$ BACNET_IFACE=eth1 BACNET_IP_PORT=47809  ./bin/bacwp 1234 0 2 77 0 -1 7 "AI instance-1" D 10.104.0.11:47808
BACnet Error: object: unknown-object
```
