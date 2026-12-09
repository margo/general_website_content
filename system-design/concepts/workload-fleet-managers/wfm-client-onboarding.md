# WFM Client Onboarding

To enable workload management, a WFM Client establishes trust and a managing relationship with the End User's selected Workload Fleet Manager. This supports late binding, a critical Margo non-functional requirement that lets a WFM Client bind to any Margo-compatible Workload Fleet Manager.

Onboarding covers three core functions:

- establishing mutual trust between the WFM Client and the WFM;
- giving the WFM Client a verifiable identity the WFM recognizes; and
- reporting Workload Target profiles so the WFM can make workload placement decisions.

## Identity and trust

Identity for the WFM Client comes from the [Margo Identity and Authorization Framework (MIAF)](../../specification/identity/identity-framework.md). Rather than a trust anchor and an identifier that live only at one WFM, MIAF issues identities at the level of a [Trust Domain](../../personas-and-definitions/technical-lexicon.md#trust-domain), where they are recognized across vendors.

Each WFM Client holds an [X.509-SVID](../../personas-and-definitions/technical-lexicon.md#svid) naming the client within the Trust Domain, under the WFM that issues it. The WFM holds its own SVID naming the WFM. An operator provisions both before the client first connects, following the [WFM Identity Profile](../../specification/identity/wfm-identity-profile.md). The operator can install a key pair it generated, or the client can generate its own key pair and export a certificate signing request (see [acquisition modes](../../specification/identity/credential-provisioning.md#acquisition-modes)). In both cases, the operator assigns the identity, and the SVID reaches the client out of band through the operator's provisioning channel.

This identity is separate from the [Workload Target ID](../../personas-and-definitions/technical-lexicon.md#workload-target-id) used to address each Workload Target the client reports. The Workload Target ID tells the WFM where to direct workloads, while the SVID is what the WFM authenticates and authorizes. Changing a Workload Target ID therefore has no effect on trust.

## Establishing trust

Trust between the WFM Client and the WFM is **mutual**, carried at the transport layer by mTLS. Each side presents its SVID and validates the other's against the Trust Domain's [Trust Bundle](../../personas-and-definitions/technical-lexicon.md#trust-bundle).

Before it can validate anything, the client needs the Trust Bundle. An operator can deliver it out of band through the provisioning channel, or the client can retrieve it over HTTPS. Because an HTTPS retrieval predates any MIAF-issued trust, the client authenticates that connection using an initial trust mechanism set up out of band: a configured set of trust anchors, or operator-provisioned certificate pins. Once the client holds the bundle, it is the authoritative source for validating identities within the Trust Domain.

When the client connects to the WFM:

- it validates the WFM's SVID against the Trust Bundle and confirms the WFM is the one named in its own SVID, so it does not connect to the wrong WFM; and
- the WFM validates the client's SVID against the Trust Bundle and confirms the client belongs to its own namespace.

Belonging to the namespace is not the same as permission to use the API. A valid SVID tells the WFM the client was issued for it, but the WFM serves a client only once its operator has added that client to an **accepted-client policy**. This policy is where the operator decides which clients a WFM manages, and removing a client from it is how the operator later ends the relationship.

mTLS is used deliberately here: it authenticates both parties at the transport layer and removes the need for the WFM Client to sign each request at the application layer. In topologies where a TLS-offloading reverse proxy terminates the connection, the proxy validates the client's SVID and forwards the authenticated identity to the WFM backend over an operator-trusted boundary.

## Profile reporting

Once trust is established, the WFM Client reports the profile of each Workload Target it manages to the WFM using the [Profile API](../../specification/margo-management-interface/profiles.md). This is the first exchange after the client connects, and it gives the WFM the information it needs to pair workloads with compatible devices.

## The flow, end to end

```mermaid
sequenceDiagram
    autonumber
    participant Operator
    participant Client as WFM Client
    participant MIS as Margo Identity Service
    participant WFM

    Note over Operator,WFM: Provisioning (out of band)
    Operator->>Client: Install SVID, initial trust anchors,<br/>and endpoint URL
    Operator->>WFM: Install WFM SVID,<br/>add client to accepted-client policy

    Note over Client,MIS: Trust material retrieval
    Client->>MIS: GET discovery document (optional)
    MIS-->>Client: Trust Domain + Trust Bundle URI
    Client->>MIS: GET Trust Bundle
    MIS-->>Client: Trust anchors for the Trust Domain

    Note over Client,WFM: Mutual authentication (mTLS)
    Client->>WFM: Connect, presenting client SVID
    WFM-->>Client: Presents WFM SVID
    Client->>Client: Validate WFM SVID, confirm WFM matches its own SVID
    WFM->>WFM: Validate client SVID, check namespace and policy

    Note over Client,WFM: Management Interface exchanges
    Client->>WFM: Report Workload Target profiles
    Client->>WFM: Poll desired state, report deployment status
```

## Relevant Links

Please follow the subsequent links to view more technical information on the concepts described above:

- [Margo Identity and Authorization Framework](../../specification/identity/identity-framework.md)
- [WFM Identity Profile](../../specification/identity/wfm-identity-profile.md)
- [Credential Provisioning and Acquisition](../../specification/identity/credential-provisioning.md)
- [Trust Bundle and Discovery Endpoints](../../specification/identity/trust-bundle-and-discovery.md)
- [Identity Lifecycle and Operator Playbooks](../../specification/identity/identity-lifecycle.md)
- [API Requirements and Security](../../specification/margo-management-interface/api-requirements-and-security.md)
- [Profile API](../../specification/margo-management-interface/profiles.md)
