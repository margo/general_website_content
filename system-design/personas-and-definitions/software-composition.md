# Software Composition

[Applications][application] can be found in completely different stages:

1. "Application Packaging": application has been prepared and made ready for deployment.
2. "Application Deployment" (AKA Runtime): application has been made available and accessible on the Workload Target.

Distinguishing which stage terminology refers to is important to understand the scope of following definitions.

ℹ️ _Note_: Logically there is another intermediate stage: "Application Staging".
This is the stage in which the application is set up, configured, and made available for use to the Workload Target, but has not yet been deployed (started) to be used.
As of now this stage is out of scope in the Margo specification and not being considered.

## Terminology Scoping

This section does not declare terminology, that is the task of the [Technical Lexicon](technical-lexicon), but rather tries to scope some of the terms to the above mentioned stages.

### Application

The term [application][application] applies to all stages.

### Workload

The term [Workload][workload] applies only to [running software](#2-software-deployment).

[Workloads][workload] are the result of deploying [Components][component].

### Component

The term [Component][component] applies to the resources available in [packaged software](#1-software-packaging) that get deployed as [Workloads][workload].

Some [providers][provider-model] might support that multiple [Workload][workload] replicas are deployed from a single [Component][component].

[Components][component] are made available over [Component Registries][component-registry].

Different deployment technology [components][component] might have different shapes depending on their type and on which stage is being considered:

1. OCI blobs containing the instructional manifests for deploying the workload
2. OCI container images containing runnable code

## Stages

### 1. Software Packaging

```mermaid
C4Context
    title Software Packaging stage

    Enterprise_Boundary(be, "Backend") {
        System(app, "ApplicationDescription", "Application Package")
    }
    UpdateElementStyle(app, $fontColor="white", $bgColor="blue", $borderColor="grey")
```

Software at rest is made available as an Application Package, which is a folder with a Margo-defined structure comprising the software application. This Application Package contains:

- An [Application Description][application-description] that is a Margo-specific way to define the composition of one or more [Components][component]. These [Components][component] are linked in the Application Description document, are deployable as workloads, and are provided in a Margo-supported way via [deployment technology](../deployment-technology-specifications/registry.md) specifications.
- Some application resources: icon, license(s), release notes,...

[Application Packages][application-package] and [Components][component] are managed and hosted separately:

- [Application Registries][application-registry] store [Application Descriptions][application-description] and their associated application resources. An [Application Registry][application-registry] is compliant with the [OCI Registry API (v1.1.0)](https://github.com/opencontainers/distribution-spec/blob/v1.1.0/spec.md).
- [Component Registries][component-registry] store [Components][component]

The following diagram shows, at hand of an example, the relationship between an [Application Package][application-package] and the [Components][component] listed within its [Deployment Profiles][deployment-profile]:

```mermaid
C4Component
    title Application Bundling: Example 1 - Multiple deployment technology deployment profiles provided

    System_Boundary(ar, "Application Registry") {
        System_Boundary(ab1, "Application Package 1") {
            Component(atb1, "Application Package", "Reference")

            System_Boundary(c99, "Resources") {
                Component(rd, "Resources", "Directory")
                Component(ic, "Icon", "File(s)")
                Component(lc, "License", "File(s)")
                Component(rn, "Release Notes", "File(s)")
                Rel(rd, ic, "contains")
                Rel(rd, lc, "contains")
                Rel(rd, rn, "contains")
            }

            System_Boundary(c1, "Application Description") {
                Component(ad, "Application Description", "ApplicationDescription", "YAML document")
                System_Boundary(c2, "deploymentProfiles") {
                    System_Boundary(c3, "Deployment Technology A") {
                        Component(wldh1, "Technology A WorkloadArtifact 1", "Section in YAML document")
                    }
                    System_Boundary(c4, "Deployment Technology B") {
                        Component(wldc1, "Technology B WorkloadArtifact 1", "Section in YAML document")
                    }
                }
                Rel(ad,wldh1, "defines")
                Rel(ad,wldc1, "defines")
            }

            Rel(atb1, ad, "requires")
            Rel(atb1, rd, "requires")
        }
    }

    System_Boundary(crr, "Component Registry") {
        Component(hc1, "Technology A Manifests", "Component")
        Component(cc1, "Technology B Manifests", "Component")
    }

    Rel(wldh1, hc1, "refers")
    Rel(wldc1, cc1, "refers")

    UpdateElementStyle(ad, $fontColor="white", $bgColor="blue", $borderColor="grey")
    UpdateElementStyle(hc1, $fontColor="black", $bgColor="khaki", $borderColor="grey")
    UpdateElementStyle(cc1, $fontColor="black", $bgColor="lightsalmon", $borderColor="grey")
```

The application and contained components are typically configurable with the option of providing default values.

### 2. Software Deployment

When a Workload Target gets the instruction to run an [Application][application] (over a desired-state specified with an [`ApplicationDeployment` object][deployment-definition]), its [Workload Fleet Management Client][wfmc] interacts with the [providers][provider-model].
That way all [Workloads][workload] needed for an [Application][application] should get started and the desired state should be reached.

```mermaid
C4Context
    title Software Deployment stage

    UpdateLayoutConfig($c4BoundaryInRow="1", $c4ShapeInRow="2")

    Enterprise_Boundary(be, "Backend") {
        System(apdb, "ApplicationDeployment", "Application Deployment specification")
        System(appb, "ApplicationDescription", "Application Package")
        System(cmp, "Component")
        Rel(appb, apdb, "instantiation")
        Rel(appb, cmp, "requires")
    }

    Enterprise_Boundary(dev, "Workload Target") {
        System(apdd, "ApplicationDeployment", "Application Deployment specification")
        System(wls, "Workload")
        Rel(apdd, wls, "configures")
    }

    BiRel(apdb, apdd, "same")
    Rel(cmp, wls, "instantiation")
    UpdateElementStyle(appb, $fontColor="black", $bgColor="blue", $borderColor="grey")
    UpdateElementStyle(appd, $fontColor="black", $bgColor="blue", $borderColor="grey")
    UpdateElementStyle(apdb, $fontColor="black", $bgColor="green", $borderColor="grey")
    UpdateElementStyle(apdd, $fontColor="black", $bgColor="green", $borderColor="grey")
```

In this stage the [providers][provider-model] are responsible for managing the individual [Workloads][workload].

The workload target uses whatever applicable deployment technology APIs are available to deploy the workload using the manifests described in the supported deployment technology specification.

The following diagram shows the result of reaching the desired state for an [Application][application] with a [Deployment Profile][deployment-profile].

```mermaid
C4Component
    title Application Deployment: Example deployment technology deployment profile

    UpdateLayoutConfig($c4BoundaryInRow="3", $c4ShapeInRow="1")

    System_Boundary(dev1, "Workload Target 1") {
        System_Boundary(woa1, "Workload Fleet Management Client") {
            Component(atb1, "Application Deployment 1", "ApplicationDeployment", "YAML document")
        }

        System_Boundary(hel1, "Example Deployment Technology") {
            Component(hc1, "Deployment Manifest 1")
            Component(hc2, "Deployment Manifest 2")
        }

        System_Boundary(kbl1, "OCI Runtime") {
            Component(pod1, "Pod 1")
            Component(pod2, "Pod 2")
            Component(pod3, "Pod 3")
        }
    }

    Rel(atb1, hc1, "refers")
    Rel(hc1, pod1, "refers")
    Rel(atb1, hc2, "refers")
    Rel(hc2, pod2, "refers")
    Rel(hc2, pod3, "refers")
    Rel(hc2, pod3, "refers")

    UpdateElementStyle(atb1, $fontColor="white", $bgColor="blue", $borderColor="grey")
```

[application-description]: ../specification/applications/application-description
[application-package]: ../concepts/applications/application-package
[application-registry]: technical-lexicon#application-registry
[component]: technical-lexicon#component
[workload]: technical-lexicon#workload
[application]: technical-lexicon#application
[component-registry]: technical-lexicon#component-registry
[deployment-definition]: ../specification/margo-management-interface/desired-state#applicationdeployment-yaml-definition
[provider-model]: technical-lexicon#provider-model
[wfmc]: technical-lexicon#workload-fleet-management-client
[deployment-profile]: ../specification/applications/application-description#deploymentprofile-attributes
