# Workload Targets

Margo Workload Targets are defined by the characteristics they provide to the Margo ecosystem. When a WFM Client onboards with a workload fleet manager, it reports the [profile](../workload-fleet-managers/workload-target-profiles.md) of each Workload Target it manages, and the fleet manager uses that information to decide which workloads each Workload Target can host. Reported characteristics fall into the following categories.

> **Note:** Workload Targets are often called devices. Margo follows cloud native workload design, which abstracts the physical device into the resources it makes available to workloads. Device management, including the devices themselves, will be covered in a future version of Margo.

## Supported Deployment Technologies

This describes the type of workload manifests the Workload Target can interpret and apply to its local workload runtime. See the deployment technology [Registry](../../deployment-technology-specifications/registry.md) for a listing of the supported Margo community deployment technologies.

## Supported Runtimes

This describes the workload runtime available on the Workload Target to execute deployed workloads. See the applicable deployment technology specification for details on the supported runtimes for each deployment technology.

## Compute Resources

To ensure a Workload Target can host the workloads assigned to it, it reports the compute resources it makes available to Margo. These resources are reported during the final stage of onboarding and updated whenever a change occurs, so the fleet manager can always match workload requirements against real, available capacity. See the applicable deployment technology specification for details on the deployment technology's reported characteristics.

## Gateway Services

Gateway services add flexibility at the edge compute layer by connecting devices that do not host a WFM Client of their own. A gateway service can act as an **opaque gateway service**, which combines the characteristics of several downstream devices and presents them to the fleet manager as a single Workload Target, or as a **see-thru gateway service**, which reports each downstream device as its own Workload Target so the fleet manager can see and target them individually. For the full description of gateway service behavior, see [Gateway Services](../gateways/gateways.md).
