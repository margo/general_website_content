# Gateway Services

A Margo gateway service allows one or several non-Margo devices to connect to and be managed by a Margo Workload Fleet Manager (WFM). The service translates communication between those devices and the WFM, so hardware that cannot host a WFM Client of its own is still presented to the WFM as a Workload Target.

A Margo gateway service can run on a server, within a device, or on dedicated hardware. Dedicated hardware running the service is sometimes called a gateway device, but that term describes where the service runs, not a separate kind of Margo component.

Gateway services determine how downstream devices appear to the WFM as Workload Targets, and can be divided into 3 types:

* **Transparent gateway services** are not visible to the WFM. They provide a WFM Client for each downstream device they connect, so each device appears to the WFM as its own Workload Target.
* **See-thru gateway services** are visible to the WFM and act on behalf of one or more downstream devices. They host a single WFM Client for all the downstream devices they connect and report each device as a separate Workload Target with its own profile.
* **Opaque gateway services** hide the downstream devices they connect from the WFM. They present a single Workload Target with the combined profile of all the downstream devices they connect.

![Gateway Types](../../figures/gateway-types.drawio.svg)
