# Workload Targets

Margo Workload Targets are defined by the characteristics they provide to the Margo ecosystem. When a WFM Client onboards with a workload fleet manager, it reports the [profile](../workload-fleet-managers/workload-target-profiles.md) of each Workload Target it manages, and the fleet manager uses that information to decide which workloads each Workload Target can host. Reported characteristics fall into the following categories.

> **Note:** Workload Targets are often called devices. Margo follows cloud native workload design, which abstracts the physical device into the resources it makes available to workloads. Device management, including the devices themselves, will be covered in a future version of Margo.

## Supported Deployment Technologies

This describes the type of workload manifests the Workload Target can interpret and apply to its local workload runtime. Common examples are Helm and Compose manifests.

## Supported Runtimes

This describes the workload runtime available on the Workload Target to execute deployed workloads. Margo currently supports the OCI runtime. Additional runtimes may be added in the future. A Workload Target may report more than one runtime.

## Compute Resources

To ensure a Workload Target can host the workloads assigned to it, it reports the compute resources it makes available to Margo, including CPU, memory, and storage, along with peripherals and network interfaces. These resources are reported during the final stage of onboarding and updated whenever a change occurs, so the fleet manager can always match workload requirements against real, available capacity.

## Gateway Services

Gateway services add flexibility at the edge compute layer by connecting devices that do not host a WFM Client of their own. A gateway service can act as an **opaque gateway service**, which combines the characteristics of several downstream devices and presents them to the fleet manager as a single Workload Target, or as a **see-thru gateway service**, which reports each downstream device as its own Workload Target so the fleet manager can see and target them individually. For the full description of gateway service behavior, see [Gateway Services](../gateways/gateways.md).
