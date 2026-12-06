# Daikin G3 wireless migration / 大金 G3 免拆迁移

仅用于带屏幕的 **BRY88BBA15G / SENSOR3_ESP32**。先免拆更新 ESP32，保留原厂屏幕；随后可在设备网页直接安装社区屏幕 MCU。免拆迁移还要求原厂 ESP32 包含动态下载 MQTT 根证书的功能（已验证于 `V01.02.00` / `Oct 22 2024`）；更早期原厂固件（已确认于 `Sep 15 2023`）需先拆机通过串口刷入社区 ESP32。

请从[下载页](https://phicomm-io.github.io/#daikin-g3-downloads)获取当前 RC6 的完整 `daikin_G3_migration.tar.gz` 与配套 G3 固件，或使用更新的兼容版本。不要混用不同发布的脚本、ESP32 和屏幕 MCU。校验同一发布的 `SHA256SUMS`。

For **BRY88BBA15G / SENSOR3_ESP32**. Migrate ESP32 first, preserving the stock screen. The device WebUI can then install the community screen MCU directly. Wireless migration also requires a stock ESP32 build with dynamic MQTT CA download support (verified on `V01.02.00` / `Oct 22 2024`); earlier stock builds (confirmed on `Sep 15 2023`) require disassembling the detector and flashing ESP32 over serial first. Use the complete current RC6 migration bundle and matching G3 firmware from the [download page](https://phicomm-io.github.io/#daikin-g3-downloads), or a newer compatible release. Verify its `SHA256SUMS` and use tools and images from the same release.

The detector must boot and connect to Wi-Fi. Prepare Python 3, OpenSSL, Docker Compose, per-device DNS control, and a Bluetooth-equipped Linux host or Mac. Linux uses BlueZ and `python3-dbus`; macOS also needs Xcode Command Line Tools. The temporary services emulate the factory gateway, MQTT and HTTPS endpoints on your LAN.

## 1. Prepare a temporary LAN service

Use a wired, always-awake service host reachable by the detector. `ADDRESS` below is that host's reachable IPv4 address. Bluetooth provisioning may run on a separate nearby Linux host over SSH. `DEVICE` is the detector's **actual Wi-Fi STA MAC**, obtained from DHCP/the device label, not the virtual gateway MAC or Bluetooth address. Replace the examples before running.

```sh
python3 init.py --address 192.168.1.10 --device AABBCCDDEEFF --output ./lab
# Linux may need sudo for Docker; run init.py as your normal user.
docker compose -f ./lab/compose.json up -d
```

The initial service offers **no update**. Ports LAN TCP 443 and 8883 must be free and reachable by the detector. Keep this temporary anonymous compatibility broker on your trusted LAN; remove it after migration.

### TLS certificate check / TLS 证书检查

The detector receives `lab/ca.pem` over the temporary HTTPS service and then uses it to verify MQTT on port 8883. Check the generated certificate before starting the detector:

设备会通过临时 HTTPS 服务下载 `lab/ca.pem`，再用它校验 8883 端口的 MQTT。启动设备前先检查证书：

```sh
openssl x509 -in ./lab/ca.pem -noout -text | grep -A1 'Basic Constraints'
```

The output must contain `CA:TRUE`. If it is missing, the archive has the older certificate generator. Do not reprovision Wi-Fi; replace the lab certificate and restart the two containers. Replace `192.168.1.10` below with the service host address:

输出必须包含 `CA:TRUE`。如果没有，不要重新配 Wi-Fi；替换临时服务证书后重启容器。下面的 `192.168.1.10` 替换为服务主机地址：

```sh
docker compose -f ./lab/compose.json down
cd ./lab
cp ca.pem ca.pem.before
cp server.key server.key.before
HOST_IP=192.168.1.10
cat > openssl-g3.cnf <<EOF
[req]
prompt = no
distinguished_name = dn
x509_extensions = ext

[dn]
CN = newlifemulti.daikin-china.com.cn

[ext]
basicConstraints = critical,CA:TRUE
keyUsage = critical,digitalSignature,keyEncipherment,keyCertSign,cRLSign
extendedKeyUsage = serverAuth
subjectAltName = DNS:newlifemulti.daikin-china.com.cn,DNS:newlifemulti-cdh.daikin-china.com.cn,DNS:newlifemulti-cdh-core.daikin-china.com.cn,IP:${HOST_IP}
EOF
openssl req -x509 -newkey rsa:2048 -nodes -sha256 -days 30 \
  -config openssl-g3.cnf -extensions ext \
  -keyout server.key.new -out ca.pem.new
cp ca.pem.new server.pem.new
mv ca.pem.new ca.pem
mv server.key.new server.key
mv server.pem.new server.pem
cd ..
docker compose -f ./lab/compose.json up -d
```

`OpenSSL Error ... tlsv1 alert unknown ca` means the detector rejected the MQTT server certificate. A few such messages can occur during the first retry; continue only if the log later shows `New client connected ... as SENSOR:<STA_MAC>`. Repeated errors without that line indicate the certificate must be repaired.

`OpenSSL Error ... tlsv1 alert unknown ca` 表示设备拒绝了 MQTT 服务端证书。首次重试时可能出现少量这类日志；只有随后出现 `New client connected ... as SENSOR:<STA_MAC>` 才能继续。没有该行而持续报错时，需要按上面步骤修复证书。

If `ca.pem` already includes `CA:TRUE` and HTTPS logs show `/jwt/getToken` succeeding (`200`) with no requests to `/gateway/getCaCertificateInfo` or `/mqtt/root-ca.pem` while MQTT repeats `tlsv1 alert unknown ca` (`mbedtls -0x2700` on UART0), the detector's stock ESP32 firmware lacks dynamic CA download and trusts only its hardcoded DigiCert root CA. Flash `daikin_BRY88BBA15G.all.bin` at `0x0` over UART0 serial instead; the screen MCU can still be installed afterward via WebUI.

如果 `ca.pem` 已包含 `CA:TRUE`，且 HTTPS 日志显示 `/jwt/getToken` 返回 `200`，但始终没有 `/gateway/getCaCertificateInfo` 或 `/mqtt/root-ca.pem` 请求而 MQTT 持续报错 `tlsv1 alert unknown ca`（UART0 日志为 `mbedtls -0x2700`），说明该机原厂 ESP32 不支持动态下载根证书（仅信任内置 DigiCert CA）。请改用串口从 `0x0` 刷入 `daikin_BRY88BBA15G.all.bin`，完成后仍可通过 WebUI 安装屏幕 MCU。

## 2. Provision the factory firmware

Configure the three per-device DNS overrides below before provisioning. If already provisioned with a working gateway association, keep it. Otherwise short-press the separate recessed rear network button. Do not long-press. `gateway_mac=020000000001` is a **virtual IP Box**, not the device identity; `gateway_ip` is the service host's reachable address.

### Linux / BlueZ

Use the system Python with `python3-dbus` and a powered BlueZ adapter (Debian/Ubuntu: `sudo apt install bluez python3-dbus`). Scan with `bluetoothctl scan on`, record the selected `SENSOR3_…` name and **BLE address**, then stop that scan with `bluetoothctl scan off`. Copy `wifi.example.json` to a private file, run `chmod 600`, and fill in its fields. Do not derive the Wi-Fi STA MAC from the BLE address.

```sh
cp wifi.example.json /private/path/wifi.json
chmod 600 /private/path/wifi.json
# Edit the private JSON, then run on the Bluetooth host:
/usr/bin/python3 provision_linux.py < /private/path/wifi.json
# Or send it over SSH without storing Wi-Fi credentials on the remote host:
ssh USER@BLUETOOTH_HOST '/usr/bin/python3 /path/provision_linux.py' < /private/path/wifi.json
```

The tool selects the exact name/address, checks the BLUFi response and sends the factory custom message. Check DHCP and gateway association after provisioning. The detector normally closes Bluetooth after Wi-Fi provisioning; short-press the network button again before resending. To send only the gateway MAC, set `"operation": "gateway"` in the private JSON.

### macOS / CoreBluetooth

Copy `wifi.example.plist` to a private file, set permissions `chmod 600`, and fill in the 2.4 GHz SSID/password, selected BLE `device_name` and service host's `gateway_ip`.

```sh
./build_macos.sh
./IotcloudG3Provision.app/Contents/MacOS/provision /absolute/path/to/wifi.plist
```

Allow the app's macOS Bluetooth request. The custom provisioning message includes Wi-Fi plus gateway identity; a generic ESP32 provisioning app is insufficient. To resend only gateway identity, add `<key>operation</key><string>gateway</string>` to the plist. Never commit filled Wi-Fi files.

### Per-device DNS and gateway acknowledgements

For **only this detector**, redirect these three DNS names to the service host and configure its DHCP DNS to use that resolver:

```text
newlifemulti.daikin-china.com.cn
newlifemulti-cdh.daikin-china.com.cn
newlifemulti-cdh-core.daikin-china.com.cn
```

Renew the detector's DHCP lease or restart it normally so it uses the new DNS. Do not redirect other devices or the whole network. Keep the gateway acknowledgements running in another terminal (three-minute default; increase within 3600 seconds if needed):

```sh
python3 local_gateway_responder.py --device AABBCCDDEEFF \
  --gateway 020000000001 --host 192.168.1.10 \
  --empty-gateway --weather-code 1 --seconds 600
```

Run only one responder for this device. The host replies to the selected detector and reports no associated HVAC equipment. On stock MCU `SV.04.00.01.00`, an empty weather response keeps the device retrying weather and prevents it reaching gateway/OTA preparation. `--weather-code 1` supplies a temporary synthetic icon code; temperature, humidity and PM2.5 use missing-value sentinels. Configure a real weather provider in the community WebUI after migration.

Wait for acknowledgements for `snapshot_upload`, `get_weather`, `login_ipbox`, `get_filter_sensor3` and `get_error_sensor3` before triggering OTA. Confirm HTTPS traffic with `docker compose -f ./lab/compose.json logs -f https`.

## 3. Offer and trigger ESP32 only

Download the current release’s **G3 raw ESP32 application** `daikin_BRY88BBA15G.ota.bin.raw` and verify `SHA256SUMS`. Do not use a G1/G2 image, `all.bin`, `.signed`, or the MCU image. `V99.00.00` below is the tested temporary stock OTA target label, used consistently in both commands; after reboot the community firmware reports its own Git-derived version.

```sh
python3 enable.py --directory ./lab --device AABBCCDDEEFF \
  --firmware ./daikin_BRY88BBA15G.ota.bin.raw --version V99.00.00
docker compose -f ./lab/compose.json up -d --no-deps --force-recreate https
python3 trigger.py --device AABBCCDDEEFF --host 192.168.1.10 \
  --version V99.00.00 --trigger-esp32
```

`enable.py` keeps the original broker CA/key. `trigger.py` publishes exactly one non-retained ESP32-only command. Leave power connected during download/reboot. Check the HTTPS log for `artifact-start`/`artifact` (HTTP 200 with the full byte count), then find the detector's DHCP address and open its device page. Verify RC6, actual device identity, Wi-Fi and sensor readings. The factory MCU continues to use its original protocol; no confirmation on the display is normally required. If it does not query/download, inspect gateway association and the three DNS responses instead of repeatedly publishing OTA.

## 4. Finish

Remove the three per-device DNS overrides and restore the original DHCP DNS. Stop the gateway responder and remove the temporary containers with `docker compose -f ./lab/compose.json down`. Remove the private lab directory and Wi-Fi JSON/plist when finished. Keep your factory backups separately.

Community updates: **Settings → Firmware** installs ESP32 updates. For the screen, update the paired ESP32 first, open the device directly on the LAN, then go to **Settings → Screen → Resources and update**. Choose **Check updates → Install screen update**, or select `daikin_G3_screen.bin` from the same release and choose **Upload and install**. Wait for **Screen firmware installed and running normally**, then check its version and sensor readings. The optional font is installed separately. Screen installation preserves the factory boot region and needs no preliminary boot backup or recovery image.

中文步骤：创建临时服务与仅本设备的 DNS → 短按背面网络键，用 Linux 或 macOS 工具配网并配置虚拟网关 → 启动一个带 `--weather-code 1 --empty-gateway` 的应答器，等天气、网关登录、滤网及错误查询得到应答 → 校验当前发布的 G3 raw 应用，启用并发送一次 ESP32 更新 → 核对网页版本与读数 → 撤销 DNS 并停止临时服务。随后可在设备局域网页的“屏幕 → 资源与升级”在线安装或上传同版屏幕应用，等待正常启动。具体设置见[中文指南](https://phicomm-io.github.io/guides/daikin-g3-guide.html)。

## Optional command-line screen installation / 可选命令行屏幕安装

The bundle includes `screen/flash_screen.py` and `screen/backup_screen_boot.py`. Install Python `msgpack` before using them. With the paired ESP32 installed, this command installs the complete application on either stock or community MCU firmware:

工具包中的脚本需要 Python `msgpack`。先更新配套 ESP32，再执行以下命令即可安装屏幕应用：

```sh
python3 -m pip install msgpack
python3 screen/flash_screen.py --url http://DEVICE_IP \
  --image ../daikin_G3_screen.bin --mode install --log install.jsonl
```

If configured, supply the management password through `IOTCLOUD_AUTH=admin:PASSWORD`. Optional backup and recovery details are in the [development guide](https://phicomm-io.github.io/guides/en/daikin-g3-development.html).

设置了管理密码时通过环境变量 `IOTCLOUD_AUTH=admin:密码` 提供。可选引导备份与恢复镜像见[开发资料](https://phicomm-io.github.io/guides/daikin-g3-development.html)。

## Local checks

```sh
python3 -m unittest discover -s . -p 'test_*.py'
```

The tests use loopback HTTPS and temporary fixtures, without changing DNS or contacting a detector.
