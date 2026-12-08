# WFM Client Onboarding

To enable workload management, a device's client establishes trust and a managing relationship with the End User's selected Workload Fleet Manager. This supports late binding, a critical Margo non-functional requirement that lets a device bind to any Margo-compatible Workload Fleet Manager.

Onboarding covers three core functions:

- establishing mutual trust between the device's client and the WFM;
- giving the WFM Client a verifiable identity the WFM recognizes; and
- reporting device profile so the WFM can make workload placement decisions.

## Identity and trust

Identity for the device's client comes from the [Margo Identity and Authorization Framework (MIAF)](../../specification/identity/identity-framework.md). Rather than a trust anchor and an identifier that live only at one WFM, MIAF issues identities at the level of a [Trust Domain](../../personas-and-definitions/technical-lexicon.md#trust-domain), where they are recognized across vendors.

Each WFM Client holds an [X.509-SVID](../../personas-and-definitions/technical-lexicon.md#svid) naming the client within the Trust Domain, under the WFM that issues it. The WFM holds its own SVID naming the WFM. The operator assigns both identities, following the [WFM Identity Profile](../../specification/identity/wfm-identity-profile.md). In the usual case, the client generates its own key pair and enrolls itself: the operator hands it a short-lived [Enrollment Token](../../personas-and-definitions/technical-lexicon.md#enrollment-token) that stands for its identity, and the client exchanges the token for its SVID at the Margo Identity Service over EST, a standard certificate enrollment protocol (see [Enrollment and Renewal](../../specification/identity/enrollment-and-renewal.md)). From then on, the client renews its SVID on its own, well before it expires. The WFM enrolls and renews its own SVID the same way. A client that cannot generate keys safely instead receives a key pair and an SVID that the operator installs through its provisioning channel (see [acquisition modes](../../specification/identity/credential-provisioning.md#acquisition-modes)).

## Establishing trust

Trust between the WFM Client and the WFM is **mutual**, carried at the transport layer by mTLS. Each side presents its SVID and validates the other's against the Trust Domain's [Trust Bundle](../../personas-and-definitions/technical-lexicon.md#trust-bundle).

Before it can validate anything, the client needs the Trust Bundle. An operator can deliver it out of band through the provisioning channel, or the client can retrieve it over HTTPS. Because an HTTPS retrieval predates any MIAF-issued trust, the client authenticates that connection using an initial trust mechanism set up out of band: a configured set of trust anchors, or operator-provisioned certificate pins. Once the client holds the bundle, it is the authoritative source for validating identities within the Trust Domain.

When the client connects to the WFM:

- it validates the WFM's SVID against the Trust Bundle and confirms the WFM is the one named in its own SVID, so it does not connect to the wrong WFM; and
- the WFM validates the client's SVID against the Trust Bundle and confirms the client belongs to its own namespace.

Belonging to the namespace is not the same as permission to use the API. A valid SVID tells the WFM the client was issued for it, but the WFM serves a client only once its operator has added that client to an **accepted-client policy**. This policy is where the operator decides which clients a WFM manages, and removing a client from it is how the operator later ends the relationship. Where the Trust Domain publishes revocation lists, the operator can also revoke the SVID of a client, or of the WFM, so that its peers reject it (see [Revocation Status](../../specification/identity/revocation-status.md)).

mTLS is used deliberately here: it authenticates both parties at the transport layer and removes the need for the WFM Client to sign each request at the application layer. In topologies where a TLS-offloading reverse proxy terminates the connection, the proxy validates the client's SVID and forwards the authenticated identity to the WFM backend over an operator-trusted boundary.

## Profile reporting

Once trust is established, the device's client reports its profile to the WFM using the [Profile API](../../specification/margo-management-interface/profiles.md). This is the first exchange after the client connects, and it gives the WFM the information it needs to pair workloads with compatible devices.

## The flow, end to end

```mermaid
sequenceDiagram
    autonumber
    participant Operator
    participant Client as WFM Client
    participant MIS as Margo Identity Service
    participant WFM

    Note over Operator,WFM: Precondition: the WFM holds its own SVID, enrolled and renewed like any principal

    Note over Operator,WFM: Provisioning (out of band)
    Operator->>MIS: Register Enrollment Token<br/>for the client's identity
    Operator->>Client: Deliver Enrollment Token, initial trust anchors,<br/>discovery and WFM endpoint URLs
    Operator->>WFM: Add client to accepted-client policy

    Note over Client,MIS: Trust material retrieval
    Client->>MIS: GET discovery document (optional)
    MIS-->>Client: Trust Bundle URI, enrollment endpoint, CRL URLs
    Client->>MIS: GET Trust Bundle
    MIS-->>Client: Trust anchors for the Trust Domain

    Note over Client,MIS: Enrollment (EST)
    Client->>Client: Generate key pair
    Client->>MIS: Enroll with certificate signing request and token
    MIS-->>Client: SVID naming the client

    Note over Client,WFM: Mutual authentication (mTLS)
    Client->>WFM: Connect, presenting client SVID
    WFM-->>Client: Presents WFM SVID
    Client->>Client: Validate WFM SVID, confirm WFM matches its own SVID
    WFM->>WFM: Validate client SVID, check namespace and policy

    Note over Client,WFM: Management Interface exchanges
    Client->>WFM: Report device profile
    Client->>WFM: Poll desired state, report deployment status

    Note over Client,MIS: Before expiry: the client renews its SVID over mTLS
```

## Relevant Links

Please follow the subsequent links to view more technical information on the concepts described above:

- [Margo Identity and Authorization Framework](../../specification/identity/identity-framework.md)
- [WFM Identity Profile](../../specification/identity/wfm-identity-profile.md)
- [Credential Provisioning and Acquisition](../../specification/identity/credential-provisioning.md)
- [Enrollment and Renewal](../../specification/identity/enrollment-and-renewal.md)
- [Revocation Status](../../specification/identity/revocation-status.md)
- [Trust Bundle and Discovery Endpoints](../../specification/identity/trust-bundle-and-discovery.md)
- [Identity Lifecycle and Operator Playbooks](../../specification/identity/identity-lifecycle.md)
- [API Requirements and Security](../../specification/margo-management-interface/api-requirements-and-security.md)
- [Profile API](../../specification/margo-management-interface/profile.md)
