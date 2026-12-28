# Digital Experience Monitor for Splunk

**Download:** [digital_experience_monitor_for_splunk-1.0.0.tgz](https://github.com/zmour/digital_experience_monitor_for_splunk/releases/latest)

![Overview, with demo data](.github/overview.png)

Is work comfortable on your Windows devices? Boot and logon time, crashes, freezes, blue screens, Wi-Fi and slow hardware, from the Universal Forwarder that you already have.

- Version: 1.0.0
- Author: Ali Zemour (ali.zemour@gmail.com)
- Needs: Splunk Cloud Platform or Splunk Enterprise, and Windows events in XML from the Universal Forwarder (TA-windows_experience_for_splunk, or your own inputs)
- The 3D chart needs Splunk Cloud Platform 10.1.2507 or Splunk Enterprise 10.2, or later

## Install

1. Install the app on your search heads.
2. Install TA-windows_experience_for_splunk on the forwarders of the Windows devices, and turn on its inputs.

## What it writes

Its own KV store collections: devices, history, problems. Nothing in your indexes.

## Limits

- No agent of its own: the app sees what Windows writes, not the time of each web page or the quality of calls
- Boot events (Diagnostics-Performance) exist on Windows client, not on Windows Server
- Events must be in XML (renderXml = true)
- The logon time is the time of the group policies, which is only a part of the logon

## Third-party content

three.js (MIT), see LICENSES/three.txt

## Indexes

The searches look in these indexes. Change the macro in Settings, Advanced search, Search macros, if your data is elsewhere.

- dx_index: index IN (main, windows, wineventlog, perfmon)

## License

Apache-2.0. Bundled libraries keep their own license.

## Screenshots

The values are samples.

![Overview](.github/screenshots/1_overview.png)

![Apps](.github/screenshots/2_apps.png)

![Device](.github/screenshots/3_device.png)

![Speed](.github/screenshots/4_speed.png)

![Guide](.github/screenshots/5_guide.png)
