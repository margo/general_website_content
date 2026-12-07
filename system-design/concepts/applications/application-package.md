# Application Package

The Application Package, which is used to [distribute an application](../../overview/applications.md) to be deployed as [workloads](../../personas-and-definitions/technical-lexicon.md#workload) on [Workload Targets](../../personas-and-definitions/technical-lexicon.md#workload-target), comprises the following elements:

- The **Application Description**: a YAML document, which is stored in a file (for example named `margo.yaml`) and contains information about the application's [metadata](../../specification/applications/application-description.md#metadata-attributes) (e.g., name, version, author, etc.), the application [components](../../personas-and-definitions/technical-lexicon.md#component), which are defined in [deployment configurations](../../specification/applications/application-description.md#deploymentprofile-attributes), and [configurable application parameters](../../specification/applications/application-description.md#defining-configurable-application-parameters).
- The **resources**, which are additional files associated with the application (human-readable description, icon, release notes, or license file) that may be used to provide more information about the application (e.g., in a UI such as an [application catalog](../../personas-and-definitions/technical-lexicon.md#application-catalog) of a [WFM](../../personas-and-definitions/technical-lexicon.md#workload-fleet-manager)).

The Application Package is distributed via an [Application Registry](./application-registry.md) and is bundled within a **repository** according to the [OCI distribution specification](https://github.com/opencontainers/distribution-spec/blob/v1.1.0/spec.md).
All files (i.e., Application Description and resource files) belonging to the Application Package are referenced as _layers_ (the equivalent term **blobs** is nowadays preferred and will be used in the rest of this document) by a **manifest** inside the repository.
The blob of the Application Description file is marked with a **mediaType** value as `application/vnd.margo.app.description.v1+yaml`.
The blobs of resource files are marked with an according **mediaType** (see list [here](../../specification/applications/application-registry.md#margo-specific-media-types)), e.g., an icon in JPEG format is marked with the mediaType `application/vnd.margo.app.icon.v1+jpeg`.
This is illustrated in the figure below and formally defined [here](../../specification/applications/application-registry.md).

```mermaid
classDiagram
direction LR
    class `my-application-description: Blob` {
      mediaType: "application/vnd.margo.app.description.v1+yaml"
        digest: "sha256:f6b7914..."
        size: 999
    }

    class `my-resources-icon: Blob` {
      mediaType: "application/vnd.margo.app.icon.v1+jpeg"
        digest: "sha256:sha256:451410b6adfdce..."
        size: 5065
    }

    class `my-margo-app-manifest: Manifest` {
      mediaType: "application/vnd.oci.image.manifest.v1+json"
      artifactType: "application/vnd.org.margo.app.v1+json"
    }

    `my-margo-app-manifest: Manifest` o-- `my-application-description: Blob`
    `my-margo-app-manifest: Manifest` o-- `my-resources-icon: Blob`
```

An application aggregates one or more [components](../../personas-and-definitions/technical-lexicon.md#component). Therefore, the [deployment profiles](../../specification/applications/application-description.md#deploymentprofile-attributes) specified in the [Application Description](../../specification/applications/application-description.md) can be defined for one or more [deployment technologies](../../deployment-technology-specifications/registry.md).

Each component links to one or more [OCI Container Images](https://github.com/opencontainers/image-spec).
The components referenced in the [Application Description](../../specification/applications/application-description.md) are stored in a [Component Registry](../../personas-and-definitions/technical-lexicon.md#component-registry), and the linked container images are provided via a [Container Image Registry](../../personas-and-definitions/technical-lexicon.md#container-image-registry).
Registries can be remote (i.e., Internet-accessible) or [local](../../concepts/applications/local-registries.md) (i.e., accessible within a local network infrastructure of the Workload Target).

The components are deployed as workloads to Workload Targets supported one or more deployment technology.

> **Note**
> A Workload Target supporting multiple deployment technologies deploy applications using only a single specified deployment technology and not per applicable deployment technology.

Margo will provide more detailed discussion and specification on the following points:

> **Investigation Needed**: Missing in the current specification are ways to define dependencies (e.g., application dependencies) as well as required infrastructure services such as storage, message queues/bus, reverse proxy, or authentication/authorization/accounting.

## Relevant Links

Please follow the subsequent link to view the technical reference of the `ApplicationDescription` format:

- [Application Description](../../specification/applications/application-description.md)
