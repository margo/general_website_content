# Workload Fleet Management

In order to achieve Margo's interoperability mission statement, the Margo Management Interface is a critical component that enables vendor interoperability between Workload Fleet Management suppliers and Compute Suppliers. These suppliers are able to utilize the open implementation provided by the Margo community as is, or follow the specification to build their own compatible client/server components.

Fleet management within Margo follows a state seeking model utilizing [provider services](../personas-and-definitions/technical-lexicon.md#provider-model) on each Workload Target to complete the orchestration defined via the desired state. See [Fleet Management concepts](../personas-and-definitions/technical-lexicon.md#fleet-management) for further details.

The main goals of the management interface are as follows:

- Workload Fleet Management suppliers are able to onboard and manage workloads on all Margo compliant Workload Targets by hosting the server side of the interface.
- Workload Targets managed by the interface client enable any Margo compliant Fleet Management solution to manage the local workloads.

## Relevant Links

Please follow the subsequent links to view more technical information regarding Margo's management interface:

- [Margo Management Interface Specification](../specification/margo-management-interface/api-requirements-and-security.md)
