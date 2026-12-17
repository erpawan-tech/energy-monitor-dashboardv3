# 3-Phase Energy Monitor Dashboard - v3

> **Archived.** This is an earlier version. The current dashboard is **[energy-monitor-dashboardv4](https://github.com/erpawan-tech/energy-monitor-dashboardv4)** (live demo, MQTT details, payload format and documentation).

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
## What this version is

Browser dashboard for a 3-phase energy monitor (ESP32 + A7670C LTE). It connects to the public test broker `wss://broker.emqx.io:8084/mqtt` over WebSocket, subscribes to the device's data and status topics and shows voltage, current, power and device status per phase. The page shows OFFLINE when no data arrives for 15 s.

| File | Content |
|---|---|
| `index.html` | page layout |
| `style.css` | styling |
| `app.js` | MQTT client and display logic (broker and topics at the top) |

## Version history

| Version | Change |
|---|---|
| [v1](https://github.com/erpawan-tech/energy-monitor-dashboard) | UI prototype with sample data |
| [v2](https://github.com/erpawan-tech/energy-monitor-dashboardv2) | live data over MQTT (WebSocket), online/offline status |
| **v3** | same code as v2 (copy) |
| [v4](https://github.com/erpawan-tech/energy-monitor-dashboardv4) | **current**: offline timeout 30 s, full documentation |

## License

[MIT](LICENSE) (c) 2026 Pawan Singh.
