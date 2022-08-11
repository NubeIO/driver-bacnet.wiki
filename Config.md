

```
g=/home/user/Downloads/bacnet-server-c-0.0.12-1a54d193.amd64 c=config.yml ./app-amd64 
```

```
server_name: My Bacnet Server
device_id: 1234
iface: eth0

bi_max: 2
bo_max: 2
bv_max: 2
ai_max: 2
ao_max: 2
av_max: 2

mqtt:
  broker_ip: 127.0.0.1
  broker_port: 1883
  debug: true
```