# Local Registries

The [Component Registry](application-registry) as well as the [Container Image Registry](application-registry) considered by Margo are the registries that need to be accessed by workload targets to download components or container images.

Customer's may prefer to use local registries to avoid reliance on public Internet-accessible registries.

The reasons for not using public registries are for example: (1) publicly hosted container images or deployment artifacts could become unavailable at some point, as the owner decides to take the container images or deployment artifacts off the public registry, (2) Internet connectivity may not be available to the workload target and hence public registries are not reachable, or (3) end-users want to host their own registries so they can do security scans and package validation.

In terms of connectivity, we can thereby distinguish mainly between the following workload target categories:

1. **Fully connected**, which means a workload target is deployed in the field (e.g., a factory shop floor) and has access to the Internet.
2. **Locally connected**, which means the workload has connectivity to a local network (e.g., factory- or enterprise-wide) and a local repository can be made reachable.
3. **Air-gapped**, which means the workload target generally is not connected and must be configured by accessing it directly (via direct network link with an Ethernet cable, or similar) for example through a technician’s laptop.

Local Component Registries or Container Image Registries can be used for all workload target categories.

In case of **fully connected**, although the workload target could reach the Internet, a local registry can still be useful (e.g., as a cache for remote registries to save on bandwidth or to have container images or deployment artifacts reliably available).

In case of **locally connected**, a local registry is required to enable the WFM Client to install a Margo application on the workload target, as the WFM client does not have Internet access. Thereby, the local registry can be set up as a _pull-through cache_ where data (e.g., container images) is cached locally when they are first retrieved from a remote source and subsequent requests for the same data are served from the local cache rather than fetching it again from the remote source.

In case of **air-gapped**, a local registry has to be accessible on the technician's laptop (or other directly connected device), which performs the application installation process.

Consult the applicable [deployment technology](../../deployment-technology-specifications/registry.md) specification for details on options for configuring a local registry.
