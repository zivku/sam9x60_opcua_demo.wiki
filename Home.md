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
```
## 2. 接著下載libmodbus
```bash
# cd ..
# mkdir opcua
# cd opcua
# sudo git clone https://github.com/stephane/libmodbus.git
# cd libmodbus
# sudo ./autogen.sh
# sudo ./configure
# sudo make
# sudo make install
# cd ..
```
## 3. 下載open62541
```bash
# git clone https://github.com/open62541/open62541.git -b v1.3.4
# cd open62541/
# git submodule update --init --recursive
```
## 4. 設定Cmake
```bash
# git clone https://github.com/open62541/open62541.git -b v1.3.4
# cd open62541/
# git submodule update --init --recursive
# mkdir build
# cd build

# sudo apt update
# sudo apt install cmake

# sudo cmake .. -DUA_ENABLE_AMALGAMATION=ON -DBUILD_SHARED_LIBS=ON -DCMAKE_C_COMPILER=/home/zivku/git/sam9x60_hobby_202404/buildroot-mchp/output/host/bin/arm-buildroot-linux-gnueabi-gcc
# sudo make
# cd ../..
需要更改CMakeLists.txt中compiler路徑
# cp /mnt/share/holystone/OPCUA/CMakeLists.txt .
# cp -r /mnt/share/holystone/OPCUA/src/ .
# mkdir bin
# cmake .
# make
bin路徑下會生成編譯好的執行檔
```

