# OPC UA 環境建立

## 1. 設定 Buildroot 環境

首先，進入 `buildroot-mchp` 目錄並執行以下命令進行配置：

```bash
# cd buildroot-mchp
# make menuconfig
	Target packages ->
		Libraries ->
			Networking ->
				[*]libmodbus
				[*]libmodsecurity 
				[*]open62541
				-*- paho-mqtt-c
				[*] paho-mqtt-cpp
		Networking applications ->
			[*] mosquitto
			[*] install the mosquitto broker (NEW)
	Save
	Exit
# make

接著下載libmodbus

