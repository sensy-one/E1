<a href="https://sensy-one.com"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/logo-dark.svg"><img alt="Sensy-One" src=".github/logo-light.svg" height="40"></picture></a>

# E1

[![Firmware](https://img.shields.io/github/v/release/sensy-one/E1?style=for-the-badge&label=firmware&color=2EA44F)](https://github.com/sensy-one/E1/releases/latest) [![Home Assistant](https://img.shields.io/badge/Home%20Assistant-ESPHome-18BCF2?style=for-the-badge&logo=homeassistant&logoColor=white)](#get-started) [![Discord](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdiscord.com%2Fapi%2Fv9%2Finvites%2FTB78Wprn66%3Fwith_counts%3Dtrue&query=%24.approximate_member_count&suffix=%20members&label=Discord&logo=discord&logoColor=white&color=5865F2&style=for-the-badge)](https://discord.com/invite/TB78Wprn66)

## Welcome

The E1 tells Home Assistant when someone is in the room, even when they sit still, and where they are. It connects locally to Home Assistant over a wired Ethernet cable, so there is no Wi-Fi to set up. You draw the zones that matter, and each zone gets its own presence, movement and target count.

This repository holds the firmware and the setup guide.

> [!IMPORTANT]
> The E1 is no longer sold. We keep supporting it: this firmware stays maintained and updated for every owner. Our current sensors are the [S1 Basic](https://sensy-one.com/products/s1-basic), [S1 Pro (WiFi)](https://sensy-one.com/products/s1-pro-multi-sense-1) and [E1 Pro (PoE-WiFi)](https://sensy-one.com/products/e1-pro-multi-sense).

## Get started

### What you need

- An Ethernet cable from a PoE switch or PoE injector. Without PoE, an Ethernet cable and a 5 V USB-C power supply.
- A router or switch on your network with DHCP turned on. Most routers do this by default.
- Home Assistant with the ESPHome integration, on the same local network as the E1.

### 1. Power on

1. Plug the Ethernet cable into the E1 and into your router, switch or PoE injector.
2. With a PoE switch or PoE injector, the Ethernet cable powers the sensor. Without PoE, also connect the 5 V USB-C power supply.
3. Wait while the sensor starts.

### 2. Connect to your network

There is nothing to set up. The E1 has no Wi-Fi, no access point and no setup page. The sensor gets its IP address from your router and appears on your network as `sensy-one-xxxxxx`, where the last six characters come from its MAC address.

1. Open your router's list of connected devices and find `sensy-one-xxxxxx`. Note its IP address.

If the E1 does not show up, check that the Ethernet link is active on your router or switch and that the sensor has power.

You can also open `http://<sensor-ip>` in your browser on the same network. It shows the sensor's own web page with its live values. You use this page later to update the firmware by hand.

### 3. Add to Home Assistant

1. In Home Assistant, go to **Settings > Devices & services**.
2. Under **Discovered**, find the ESPHome device named **Sensy One** followed by six characters from its MAC address, and select **Add**.
3. Confirm. Home Assistant does not ask for an encryption key, because the firmware does not use one.
4. Choose an area for the sensor and select **Finish**.
5. The device page shows manufacturer **Sensy-One** and model **E1 mmWave Sensor**. On the device page you see **Any Presence**, **Any Movement** and **All Targets Count** for the whole room, plus the position, speed and state of each person it tracks. The zone entities stay inactive until you draw zones in [step 4](#4-draw-your-zones). Setup is complete.

If the sensor is not discovered, select **Add integration**, choose **ESPHome** and enter the sensor's IP address. You find the IP address in your router's list of connected devices. You noted it in [step 2](#2-connect-to-your-network).

This can happen when Home Assistant and the E1 are on different networks or VLANs.

The **ESP32 | IP** entity shows the sensor's IP address, which you need for a manual update.

### 4. Draw your zones

The E1 has three detection zones and one exclusion zone. Each detection zone reports its own presence, movement and target count, so your desk, sofa or bed can each trigger their own automations. Use the exclusion zone for things that move on their own, such as a fan or a curtain. The sensor ignores everything inside it.

In Home Assistant, use the [Zone Editor](https://github.com/sensy-one/home-assistant-addons). In the add-on store it is listed as **S1 Zone editor**. This is the same tool. The add-on needs Home Assistant OS or a Supervised install, and at least one floor in Home Assistant. Create floors under **Settings > Areas, labels & zones**.

Install the Zone Editor:

1. Open [Add the Sensy-One add-on repository to Home Assistant](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fsensy-one%2Fhome-assistant-addons) and confirm, or add it by hand:
   1. In Home Assistant, go to **Settings > Add-ons > Add-on Store**.
   2. Open the menu (three dots, top right), select **Repositories**, add `https://github.com/sensy-one/home-assistant-addons` and close the dialog.
2. Find **S1 Zone editor** in the **Sensy One Add-ons** section and select **Install**.
3. Select **Start** and turn on **Show in sidebar**.

Draw the zones:

1. Open **S1 Zone editor** from the sidebar, open the **Device** list and select your E1. **Live Targets** shows the people it detects right now.
2. Select **Zone 1**, **Zone 2**, **Zone 3** or **Exclusion Zone**.
3. Click on the map to add points, up to eight per zone. Drag a point to move it, click an edge to add a point, and right-click a point to remove it. A zone needs at least three points to work.
4. Select **Save**. The zones are written to the sensor, so they keep working after a restart and when the Zone Editor is closed.
5. Walk through the room and check the result in **Live Targets**. Your zones are active.

If left and right look swapped in the Zone Editor, turn on **RADAR | Flip Y Axis** on the device page in Home Assistant.

The Zone Editor also supports the E1. If the E1 is not listed, check that its Target X and Y entities are enabled and that you have not renamed its entity IDs.

<details>
<summary>Optional: Run the Zone Editor in Docker</summary>

If your Home Assistant runs without add-ons, for example Home Assistant Container, run the Zone Editor as a Docker container instead. Follow the Docker steps in the [Zone Editor](https://github.com/sensy-one/home-assistant-addons) repository, then open `http://<docker-host-ip>:8099` in your browser.

</details>

## Firmware updates

> [!WARNING]
> Keep the E1 powered until it has restarted on the new firmware.

New firmware is published on the [Releases page](https://github.com/sensy-one/E1/releases). An update in Home Assistant or from the web page keeps your settings and zones.

### Update in Home Assistant

This needs firmware v1.2.6 or newer. The E1 checks GitHub for a new release every 6 hours, so it needs internet access.

1. When an update is available, Home Assistant shows it under **Settings > Updates** and on the device page as **ESP32 | Firmware Update**.
2. Select the update and then **Install**. Nothing is installed until you do.
3. Wait until the sensor restarts. **ESP32 | Firmware Update** on the device page now shows the new version.

On v1.1.0 to v1.2.5, do one update by hand first: see **Optional: Update by hand from the web page** under [Other ways to update](#other-ways-to-update). On v1.0.x, use **Optional: Recover or update over USB** once. After that, updates appear in Home Assistant.

### Other ways to update

<details>
<summary>Optional: Update by hand from the web page</summary>

This needs firmware v1.1.0 or newer.

1. Download the file ending in `.firmware.ota.bin` from the [latest release](https://github.com/sensy-one/E1/releases/latest).
2. Open the sensor's web page: in Home Assistant, go to **Settings > Devices & services > ESPHome**, select the E1 and select **Visit**, or open `http://<sensor-ip>` in your browser.
3. Under **OTA Update**, choose the file and select **Update**.
4. Wait until the sensor restarts. If the page stops responding, refresh it. In Home Assistant, **ESP32 | Firmware Update** on the device page now shows the new version.

</details>

<details>
<summary>Optional: Recover or update over USB</summary>

> [!CAUTION]
> A factory install can erase your zones.

Use this if the sensor no longer starts or cannot be reached over the network. Use it once if you come from firmware v1.0.x: version v1.1.0 moved to a new framework.

1. Download the file ending in `.firmware.factory.bin` from the [latest release](https://github.com/sensy-one/E1/releases/latest).
2. Disconnect the Ethernet cable and power from the E1.
3. Connect the E1 to your computer with a USB-C data cable. Some cables only charge.
4. Open [ESPHome Web](https://web.esphome.io/) in Chrome or Edge, select **Connect** and choose the serial port of the sensor.
5. Select **Install**, choose the `.firmware.factory.bin` file and wait until it finishes.
6. Disconnect the USB-C data cable and connect the E1 to Ethernet and power again.
7. If the sensor still shows in Home Assistant after it restarts, you are done. Otherwise add it again as in [step 3](#3-add-to-home-assistant), and redraw your zones if they are gone.

You do not need an ESPHome setup for this. ESPHome Web is only used to write the file.

</details>

---

Questions or ideas? Join the community on Discord or open an [issue](../../issues).

[![Join our Discord](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdiscord.com%2Fapi%2Fv9%2Finvites%2FTB78Wprn66%3Fwith_counts%3Dtrue&query=%24.approximate_member_count&suffix=%20members&label=Join%20our%20Discord&logo=discord&logoColor=white&color=5865F2&style=for-the-badge)](https://discord.com/invite/TB78Wprn66)

[sensy-one.com](https://sensy-one.com) · [Licence](LICENSE)
