# Lazy Beacon

Remote laptop status and secure shutdown control from anywhere.

Lazy Beacon lets you check whether your Windows laptop is online and send remote power commands from your phone without exposing your computer to the internet or configuring port forwarding.

> **Closed-source software**  
> This repository is used exclusively for publishing official application releases. The source code is proprietary and is not publicly available.

---

## Features

- Real-time online/offline status
- Remote shutdown requests
- Secure cloud-based communication
- No port forwarding required
- Lightweight background desktop client
- Native mobile application
- Automatic updates

---

## Architecture

```
Desktop Client  ─────►  Server  ◄─────  Mobile App
      │                               │
 Heartbeats                    Status & Commands
```

The desktop client periodically reports its status to the server. The mobile app securely communicates with the same server to view device status and issue commands.

---

## Downloads

Download the latest version from the **Releases** page.

Choose the appropriate installer for your platform and follow the installation instructions included with each release.

---

## Security

Lazy Beacon is designed with security as a primary consideration.

- All communication is authenticated.
- Devices communicate only through the backend service.
- No direct inbound connections to your computer.
- No router configuration or port forwarding required.

---

## License

Copyright © 2026 Avantark Private Limited.

All rights reserved.

Lazy Beacon is proprietary software. No part of this software, including the source code, binaries, assets, or documentation, may be copied, modified, distributed, reverse engineered, or used to create derivative works without prior written permission from Avantark Private Limited.

---

## Support

For bug reports or feature requests, please open an Issue in this repository.

For business or licensing inquiries, contact Avantark Private Limited.

---

Made with ❤️ by Avantark Private Limited.
