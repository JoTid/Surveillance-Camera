# Surveillance Camera

Surveillance camera implemented in ESPHome Builder and uses the ESP32-CAM module.

## Prerequisites

- Successfully compile with [Python](https://www.python.org/downloads/) 3.11
- In case you build the firmware using this environment, create a **`secrets.yaml`**  file in the root folder and add the following entries, customising them to fit your home environment:

  ```yaml
  # Your private Wi-Fi SSID and password
  wifi_ssid: "MySSID"
  wifi_password: "MyPassword"
  # Your privat Variables
  surveillance_cam_ha_api_key: "The Home Assistant API key is provided by the ESPHome Builder"
  surveillance_cam_ota_password: "The OTA password may be provided by the ESPHome builder"
  surveillance_cam_ap_password: "The AP password may be provided by the ESPHome builder"
  surveillance_cam_static_ip: 192.168.0.10
  surveillance_cam_gateway: 192.168.0.1
  surveillance_cam_subnet: 255.255.255.0
  ```

## Use poetry to install required packages

1. Install [poetry](https://python-poetry.org/docs/#installing-with-the-official-installer)
1. make sure you are using python 3.11: `poetry env use "D:\devtools\Python\Python311\python.exe"`
1. install required environment: `poetry install`
1. build the project: `poetry run esphome compile ./surveillance-camera.yaml`

To compile and directly flash or upload the firmware to the target use:

```shell
poetry run esphome run ./surveillance-camera.yaml
```

The following gif shows the build process:
![build process](./docs/build_process.gif)

## Recreating Poetry environment

Remove all environments: `poetry env remove --all`

Reinstall from Poetry's cache: `poetry install`
