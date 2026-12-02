# Gateway Services

A Margo gateway service allows one or several non-Margo devices to connect to and be managed by a Margo Workload Fleet Manager (WFM). The service translates communication between those devices and the WFM, so hardware that cannot host a Margo client of its own is still presented to the WFM as a Compute Target.

A Margo gateway service could run on a server, within a device, or on a dedicated device. When running on a dedicated device, it is often referred to as a gateway device.

Gateway services determine how downstream devices appear to the WFM as Compute Targets, and can be divided into 3 types:

* **Transparent gateways** are not visible by the WFM. They provide a Margo client for each downstream device they connect, making them appear as Margo devices to the WFM.
* **See-thru gateways** are visible to the WFM, they act on behalf of one or more downstream devices and each device is visible to the WFM. They host a single Margo client for all the downstream devices they connect and provide the profile of each device independently.
* **Opaque gateways** hide the downstream devices they connect to the WFM, making themselves appear as a single Margo device with the combined profile of all the downstream devices they connect.

![Gateway Types](../../figures/gateway-types.drawio.svg)
