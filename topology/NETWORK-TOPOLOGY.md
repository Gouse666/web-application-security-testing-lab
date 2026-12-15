# Network Topology

## Documented deployment

```text
+----------------------------------------------------+
| VMware Workstation                                 |
|                                                    |
|  +----------------------------------------------+  |
|  | Debian 12.x / Kali Linux guest                |  |
|  |                                              |  |
|  |  Browser / local testing tools                |  |
|  |            |                                 |  |
|  |            | http://127.0.0.1:3000           |  |
|  |            v                                 |  |
|  |  Podman port publishing                      |  |
|  |  127.0.0.1:3000 -> container:3000            |  |
|  |            |                                 |  |
|  |            v                                 |  |
|  |  +----------------------------------------+  |  |
|  |  | Container: juice-shop                  |  |  |
|  |  | Image: bkimminich/juice-shop:latest    |  |  |
|  |  | Application listens on port 3000       |  |  |
|  |  +----------------------------------------+  |  |
|  +----------------------------------------------+  |
+----------------------------------------------------+
```

## Isolation notes
The recorded Podman port mapping is `127.0.0.1:3000->3000/tcp`. Binding the published port to loopback restricts access to the guest's own loopback interface; it does not publish the application on all guest interfaces.

This is not, by itself, proof that the entire VM has no network access. The VM's VMware network mode (NAT, bridged, or host-only) was not established by the supplied terminal output. Record the selected VMware network mode and any relevant firewall rules before claiming full VM isolation.

## Verification commands

```bash
podman ps
podman port juice-shop
ss -lnt
```

Confirm that the published listener is bound to `127.0.0.1:3000`, not `0.0.0.0:3000`.
