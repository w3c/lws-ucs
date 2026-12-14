1.  <dfn>Adding, Updating, Deleting Resources in Storage</dfn> — The protocol shall allow for Resources to be added, updated and/or deleted within a Storage by authorized Entities. In general the protocol shall allow for any type of resource to be stored in a Storage, however Storage Providers may impose certain limitations, such as of type or size.

    **Issues:** [#117](https://github.com/w3c/lws-ucs/issues/117), [#124](https://github.com/w3c/lws-ucs/issues/124)  
    **Stories:** Generic Storage

1.  <dfn>Data Sharing</dfn> — The protocol shall allow an Entity to grant access to a Resource it controls to another Entity. In other words, the first Entity may allow the other Entity to perform some operations (read, modify, remove, ...) on the Resource. Access grant could be temporary, i.e., have an expiration time, or not. The first Entity shall be able to modify such delegation at a later time, by changing the expiration time or revoking the delegation altogether.

    **Issues:** [#27](https://github.com/w3c/lws-ucs/issues/27), [#118](https://github.com/w3c/lws-ucs/issues/118)  
    **Stories:** Sharing Access, Profile Sharing, Group Sharing, Health Record Access

1. <dfn>Authentication Mechanisms</dfn> — The protocol shall support centralized, federated, and/or self-sovereign types of authentication mechanism.

    **Issues:** [#25](https://github.com/w3c/lws-ucs/issues/25), [#90](https://github.com/w3c/lws-ucs/issues/90), [#115](https://github.com/w3c/lws-ucs/issues/115), [#128](https://github.com/w3c/lws-ucs/issues/128), [#39](https://github.com/w3c/lws-ucs/issues/39), [#49](https://github.com/w3c/lws-ucs/issues/49)  
    **Stories:** Identity & Credentials Management, Authentication Mechanisms

1.  <dfn>Globally Unique Identifiers</dfn> — Resources, including Entities and Storages, shall be uniquely identifiable globally. No two distinct Resources shall share the same Identifier (though a "collective" Resource with one Identifier may be comprised of several Resources, each with its own Identifier, and actions taken on the collective Resource can affect all the Resources which comprise the collective Resource). Further, a Resource may be identifiable via multiple, distinct identifiers. 

    **Issues:** [#136](https://github.com/w3c/lws-ucs/issues/136), [#108](https://github.com/w3c/lws-ucs/issues/108)  
    **Stories:** Globally Unique Identifiers

1. <dfn>Group-Based Access Control</dfn> — The protocol shall allow Controllers to define and manage Groups of Entities, apply access control rules at the group level, and dynamically propagate membership changes so that permissions update automatically as the group evolves. The protocol should also allow for group hierarchies (which may also be thought of as nested groups), e.g., Solid-admin can be defined as a subset of Solid-contributors, so all permissions given to Solid-contributors also apply to Solid-admin.

    **Issues:** [#38](https://github.com/w3c/lws-ucs/issues/38), [#102](https://github.com/w3c/lws-ucs/issues/102)  
    **Stories:** Group Sharing

1.  <dfn id="req-delegation-of-control">Delegation of Control</dfn> — The system shall allow an Entity to delegate control of a Storage to another Entity. Such delegation could be temporary &mdash; i.e., have an expiration date & time &mdash; or permanent &mdash; i.e., have an expiration date of "never" or similar. An Entity shall be able to modify their delegations at a later time, such as by changing expiration or revoking the delegation altogether.

    **Status:** Not addressed by LWS 1.0; identified as open work at the 9 November 2026 WG meeting.  
    **Stories:** Delegation of Control

1. <dfn>Subscribing to resource changes (notifications)</dfn> — The protocol shall provide a mechanism to notify relevant Entities of significant events, such as changes to Resources or updates to access permissions. For example, if access rights on a Resource change or new data is made available, the affected parties can be alerted in a timely manner. Notification delivery may be real-time (e.g., push/SSE) or via queued channels (e.g., email or inbox), respecting user preferences and privacy.

    **Issues:** [#32](https://github.com/w3c/lws-ucs/issues/32), [#100](https://github.com/w3c/lws-ucs/issues/100), [#101](https://github.com/w3c/lws-ucs/issues/101)  
    **Stories:** Notifications for Permission Changes, Real-Time Notifications, Application Notifications

1. <dfn>Server-to-server Authentication</dfn> — The protocol shall support secure authentication and authorization flows, suitable for server-to-server and backend service integration, enabling trusted services to access user Storages without interactive login. Possibilities include mutual TLS, signed JWT-based service credentials, and scoped long-lived tokens, among others.

    **Issues:** [#40](https://github.com/w3c/lws-ucs/issues/40), [#92](https://github.com/w3c/lws-ucs/issues/92)  
    **Stories:** Backend Service Integration

1. <dfn id="req-serialization-format">Serialization Format</dfn> — The protocol shall make it possible for data in a Storage to be serialized in a known format.

    **Status:** Supported: the specifications define the serializations they use.  
    **Stories:** Data Integration, Personal Information Management

1.  <dfn>Control of Storages</dfn> — An Entity shall be able to control one or more Storages across one or more Storage Providers. A Storage shall have exactly one Controller; this controller may be an abstract entity such as a group, rather than necessarily being an individual person or agent.

    **Issues:** [#130](https://github.com/w3c/lws-ucs/issues/130)  
    **Stories:** Storage Ownership

1.  <dfn id="req-discovery">Discovery</dfn> — The protocol shall allow Applications to discover a Storage's capabilities and services and to navigate its Resources without prior knowledge of the server, so that Applications work with any conforming Storage Provider. Servers should provide a discoverable description of their supported protocol versions, extensions, and features.

    **Status:** Supported. Not addressed by LWS 1.0: a description of supported protocol versions, extensions and features (under discussion in [w3c/lws-protocol#291](https://github.com/w3c/lws-protocol/issues/291)).  
    **Issues:** [#12](https://github.com/w3c/lws-ucs/issues/12), [#21](https://github.com/w3c/lws-ucs/issues/21), [#70](https://github.com/w3c/lws-ucs/issues/70), [#120](https://github.com/w3c/lws-ucs/issues/120)  
    **Stories:** Storage Description and Discovery, Bring-Your-Own-Data Apps

1.  <dfn id="req-service-independence-and-trust">Service Independence and Trust</dfn> — The protocol shall allow Entities to use independent Service Providers for identity, authorization, and storage, including self-hosted ones. The protocol shall afford Storage Providers the choice of which Identity Providers they trust, and trust shall not be transitive between Service Providers.

    **Status:** Supported.  
    **Issues:** [#127](https://github.com/w3c/lws-ucs/issues/127), [#129](https://github.com/w3c/lws-ucs/issues/129)  
    **Stories:** Trust Mechanism for Storage Providers

1.  <dfn id="req-storage-portability">Storage Portability</dfn> — The protocol shall allow the Storage Controller to copy the entire contents of a Storage, including Resource metadata and Container structure, to another Storage Provider using standard protocol operations.

    **Status:** Afforded. Not addressed by LWS 1.0: moving or transferring a Storage so that the original Storage Provider is released from responsibility for it. The WG expects to cover portability in a separate Note.  
    **Issues:** [#140](https://github.com/w3c/lws-ucs/issues/140)  
    **Stories:** Portable Storage

1. <dfn>Delegation of Access Rights</dfn> — Beyond whole-storage control delegation, the protocol shall allow an Entity who has certain access rights on a Resource to delegate a subset of those rights to another Entity, if permitted by the original owner. Such sub-delegation may be temporary or otherwise scoped, and the original grantor (or the Resource owner) shall be able to revoke or modify the original and thereby subsidiary delegated rights at any time.

    **Issues:** [#10 [UC] Administrative assistant working for department head](https://github.com/w3c/lws-ucs/issues/10), [#104 [UC] Access delegation by autonomous groups/organizations](https://github.com/w3c/lws-ucs/issues/104) <br>
    **Stories:** Administrative Assistant, Health Record Access

1. <dfn>Search and Query</dfn> — Collection of query reqs:
  
      Stories: Search Functionality, Pagination & Filtering, SPARQL Queries

    1. <dfn>pod-level query</dfn> — SPARQL queries, respecting ACLs to easily find stuff in potentially large pods
      ```
      GET <my-pod-path>/__SPARQL?query=SELECT…
      Host: <my-pod-server>
      ```
  
      **Issues:** [#45 SPARQL queries](https://github.com/w3c/lws-ucs/issues/45), [#152 query (/search)](https://github.com/w3c/lws-ucs/issues/152)  
      **Stories:** Search Functionality, SPARQL Queries

    2. <dfn>metadata query</dfn> — SPARQL queries, respecting ACLs, over server-maintained data

      e.g., on a root Container:
      ```
      GET <my-pod-path>?query=SELECT…
      Host: <my-pod-server>
      ```

      e.g., on a Resource (or nested Container)
      ```
      GET <my-pod-path>/<my-resource>?query=SELECT…
      Host: <my-pod-server>
      ```

    3. <dfn>resource-level query</dfn> — query other people's pods, respecting ACLs
      ```
      GET <my-pod-path>/<my-resource>?query=SELECT…
      Host: <my-pod-server>
      ```

    4. <dfn>query other pods</dfn> — query other people's pods, respecting ACLs
      ```
      GET <other-pod-path>/__SPARQL?query=SELECT…
      Host: <my-pod-server>
      ```

    5. <dfn>paginate,filter,sort</dfn> — To handle large result sets, the protocol shall provide features like pagination, filtering, and sorting of query results, and may support standard query languages (such as SPARQL) for advanced semantic queries over the data.

      <span class="issue">This could equally apply to protocol-level query, e.g., `GET` on an LWP Container</span>

      **Issues:** [#103 Pagination, filtering and ordering](https://github.com/w3c/lws-ucs/issues/103)
      **Stories:** Search Functionality, Pagination & Filtering, SPARQL Queries

    6. <dfn>federated query</dfn> — SPARQL queries joining external data, respecting ACLs to easily find stuff in potentially large pods

        1. <dfn>joins across multiple pods</dfn> — SPARQL queries joining pods, respecting ACLs
          ```
          GET <my-resource>?query=SELECT…FROM <other-pod-path>…
          Host: <my-pod-server>
          ```

        **Issues:** [#88 Resource Aggregation](https://github.com/w3c/lws-ucs/issues/88)  
        **Stories:** Data Integration, SPARQL Queries

        2. <dfn>joins across multiple resources</dfn> — SPARQL queries joining external data, respecting ACLs
          ```
          GET <my-resource>?query=SELECT…FROM <wikidata>…
          Host: <my-pod-server>
          ```
          ```
          GET <my-resource>?query=SELECT…SERVICE <wikidata>…
          Host: <my-pod-server>
          ```

1. <dfn id="req-profile-management">Profile Management</dfn> — The protocol shall support Entities having multiple distinct Profiles (e.g., "work" vs. "personal"), each with its own identifiers, metadata namespaces and access-control rules, so that data can be selectively shared under different personas.

    **Status:** Not addressed by LWS 1.0.  
    **Stories:** Profile Sharing

1. <dfn>Access Request Handling</dfn> — The protocol shall enable an Entity to easily request access to a Resource they are currently not authorized to access, and allow the Resource owner (or controller) to easily review and grant or deny such requests. There shall be a standard way for a requester to signal a desire for access, and for the owner to be notified and respond. This will ensure that data owners can easily share particular data upon request without preemptively granting broad access.

    **Issues:** [#11](https://github.com/w3c/lws-ucs/issues/11), [#28](https://github.com/w3c/lws-ucs/issues/28), [#78](https://github.com/w3c/lws-ucs/issues/78), [#79](https://github.com/w3c/lws-ucs/issues/79), [#92](https://github.com/w3c/lws-ucs/issues/92)  
    **Stories:** Health Record Access

1. <dfn>Consent-Based Data Sharing</dfn> —
   * The protocol shall provide a means to record and honor user consent for data sharing, including details on whom they are sharing with, what they are sharing, the purpose of the sharing, and the duration of the sharing.
   * There shall be a verifiable, auditable record of user consent (e.g., receipts or tokens) that is revocable, ensuring access removal upon withdrawal of consent.

    **Issues:** [#141](https://github.com/w3c/lws-ucs/issues/141), [#81](https://github.com/w3c/lws-ucs/issues/81)  
    **Stories:** Consent-Based Sharing

1. <dfn id="req-data-integrity-verification">Data Integrity Verification</dfn> — The protocol shall incorporate mechanisms to ensure and verify the integrity of stored data. Authorized Entities SHOULD be able to detect whether data has been tampered with or corrupted (whether at rest or in transit). For example, the system may use cryptographic hashes, signatures, and/or checksums such that clients can confirm that a Resource retrieved from Storage is exactly as originally stored by the owner.

    **Status:** Not addressed by LWS 1.0, beyond entity tags and transport security.  
    **Issues:**   
    **Stories:** Legal Reporting

1. <dfn>Contextual Access Control</dfn> — The access control mechanisms shall support context-aware policies. An Entity SHOULD be able to impose additional conditions on Resource access based on contexts such as time windows, location, and group membership status, among others. For instance, a policy could allow access only during certain hours, or only if the requesting party is within a specific role or group at the time.

    **Issues:** [#17](https://github.com/w3c/lws-ucs/issues/17), [#65](https://github.com/w3c/lws-ucs/issues/65), [#179](https://github.com/w3c/lws-ucs/issues/179)  
    **Stories:** Context-Aware Access Policies

1.  <dfn>Transfer of Control</dfn> — The protocol shall allow for an Entity to transfer, i.e., irrevocably reassign, control of a Storage to another Entity.

    **Stories:** Delegation of Control

1. <dfn>Scalable Storage Management</dfn> — The protocol shall permit flexible management of an Entity's data across multiple storage units or providers, allowing logical unification of disparate back-ends. Clients should be able to experience a single coherent Storage view even if data is split or migrated across providers, supporting scenarios like jurisdictional partitioning or provider failover.

    **Issues:** [#110](https://github.com/w3c/lws-ucs/issues/110), [#136](https://github.com/w3c/lws-ucs/issues/136)  
    **Stories:** Storage Flexibility

1. <dfn id="req-view-based-data-sharing">View-Based Data Sharing</dfn> — The protocol shall enable Controllers to define and expose derived "views" of a Resource (e.g., filtered, aggregated, or redacted subsets) such that recipients see only the authorized slice without duplicating the underlying data.

    **Status:** Not addressed by LWS 1.0.  
    **Issues:** [#63](https://github.com/w3c/lws-ucs/issues/63), [#106](https://github.com/w3c/lws-ucs/issues/106), [#116](https://github.com/w3c/lws-ucs/issues/116)  
    **Stories:** Sensor Data Sharing

1. <dfn>Loose Coupling of Underlying Protocols</dfn> — The core data access and identity interactions shall be defined abstractly, decoupled from any single transport or encoding. While HTTP(S) is expected, the protocol's semantics must be mappable to alternative or future transports (e.g., gRPC, GraphQL over WebSocket, local IPC) without changing its fundamental model.

    **Issues:** [#24](https://github.com/w3c/lws-ucs/issues/24)  
    **Stories:** API Protocol Decoupling

1. <dfn id="req-end-to-end-encryption">End-to-End Encryption</dfn> — The protocol shall enable end-to-end encryption of data such that data stored or transmitted is unreadable to anyone except the authorized parties. Even Storage Providers or network intermediaries cannot decrypt the content (only the data owner and intended recipients can). End-to-end encryption should be achievable for data at rest and in transit, using standard algorithms.

    **Status:** Not addressed by LWS 1.0, beyond transport security.  
    **Issues:** [#4](https://github.com/w3c/lws-ucs/issues/4), [#44](https://github.com/w3c/lws-ucs/issues/44)  
    **Stories:** End-to-End Encryption

1.  <dfn id="req-performance-and-scalability">Performance and Scalability</dfn> — The protocol shall support partial retrieval of large Resources, so that interrupted downloads can be resumed, and shall afford caching and conditional requests. It shall not preclude distributed or clustered deployments.

    **Status:** Supported: partial retrieval and conditional requests. Afforded: caching and distributed deployments. Not addressed by LWS 1.0: resumable uploads.  
    **Issues:** [#18](https://github.com/w3c/lws-ucs/issues/18), [#72](https://github.com/w3c/lws-ucs/issues/72)  
    **Stories:** Large File Uploads, Performant Access Control

1. <dfn id="req-federated-data-queries">Federated Data Queries</dfn> — The protocol shall support Clients performing queries across multiple Storages (including Federated SPARQL), aggregating and returning results transparently while maintaining each Storage's access controls.

    **Status:** Not addressed by LWS 1.0.  
    **Issues:** [#88](https://github.com/w3c/lws-ucs/issues/88)  
    **Stories:** Data Integration, SPARQL Queries

1. <dfn id="req-resource-versioning">Resource Versioning</dfn> — The protocol shall support maintaining and retrieving previous versions of Resources. Authorized Entities should be able to recover or inspect earlier versions of data (including metadata and access control states) to enable modification audits and change reversion, including recovery from accidental deletions. This helps ensure data durability and traceability over time.

    **Status:** Not addressed by LWS 1.0.  
    **Stories:** Generic Storage

1. <dfn id="req-inbox">Inbox (notifications)</dfn> — The protocol shall provide a mechanism for users (or their agents/applications) to exchange messages or data directly via their Storages in a standardized way, enabling built-in collaboration without relying on external messaging services. For example, a user should be able to send a message, notification, or invite to another user's Storage (with appropriate authorization), and the receiving user's client can retrieve or be alerted to this message.

    **Status:** Not addressed by LWS 1.0, except inboxes for access requests and grants, covered by Access Requests and Grants.  
    **Issues:** [#22](https://github.com/w3c/lws-ucs/issues/22), [#99](https://github.com/w3c/lws-ucs/issues/99)  
    **Stories:** Universal Communication

1. <dfn id="req-personal-data-projection">Personal Data Projection</dfn> — The protocol shall provide a mechanism to support automatic transformation (projection) of personal data in formats consumable by non-LWS applications (e.g., JSON, vCard), without duplicating underlying resources, to prevent data silos and provide compatibility and interoperability with existing Web standards. (This may also apply to converting from one LWS data schema or structure to another, for interoperability across LWS applications.)

    **Status:** Not addressed by LWS 1.0.  
    **Issues:** [#2](https://github.com/w3c/lws-ucs/issues/2)  
    **Stories:** Personal Information Management

1.  <dfn id="req-auditable-trail">Auditable Trail</dfn> — The protocol shall make it possible for an authorized Entity to access an auditable log of all access requests and grants to Resources and all read/write/delete of Resources. This log shall include verifiable receipts or acknowledgements when Resources (such as digital goods) are created, modified, delivered, or accessed, ensuring publishers can confirm successful delivery or consumption.

    **Status:** Not addressed by LWS 1.0.  
    **Issues:** [#84](https://github.com/w3c/lws-ucs/issues/84), [#85](https://github.com/w3c/lws-ucs/issues/85)
    **Stories:** Administrative Assistant, Legal Reporting, Health Record Access, Digital Goods Delivery

1.  <dfn id="req-concurrency-and-offline-use">Concurrency and Offline Use</dfn> — The protocol shall support detecting concurrent changes, so that updates do not silently overwrite one another, and partial updates to Resources. Together with Notifications, this shall afford Applications that work offline and synchronize safely on reconnection.

    **Status:** Supported: detecting concurrent changes and partial updates. Afforded: offline use and synchronization. Not addressed by LWS 1.0: locking and automatic merging of concurrent edits.  
    **Issues:** [#146](https://github.com/w3c/lws-ucs/issues/146)  
    **Stories:** Semantic Collaboration, Offline Data Access, Storage Listening

1. <dfn>Self-Describing Website Publication</dfn> — The protocol shall support publication of self-describing websites with persistent URIs directly from a Storage, enabling durable, interoperable content hosting.

    **Issues:** [#31](https://github.com/w3c/lws-ucs/issues/31)  
    **Stories:** Website Creation

1. <dfn>Timeseries Data Support</dfn> — The protocol shall include primitives for storing, querying, and aggregating time series Resources, supporting configurable resolution limits and multidimensional analysis for data like IoT streams or metrics.

    **Issues:** [#6](https://github.com/w3c/lws-ucs/issues/6)  
    **Stories:** Timeseries Storage

1. <dfn id="req-legal-basis-enforcement">Legal Basis Enforcement</dfn> — The protocol shall support associating access control decisions with legal bases or policies. For example, implementers should be able to tag data access rules with specific legal grounds (such as "Consent – GDPR Article 6(1)(a)" or "Contract – GDPR Article 6(1)(b)"), and record these as metadata alongside audit trails.

    **Status:** Afforded: an access grant can state the purpose of access, and enforcing a legal basis is left to implementations.  
    **Issues:** [#80](https://github.com/w3c/lws-ucs/issues/80), [#77](https://github.com/w3c/lws-ucs/issues/77)  
    **Stories:** Legal Grounds Support

1. <dfn id="req-profile-interaction-ui">Profile Interaction UI</dfn> — The protocol shall define a standard method for clients to fetch and display an Entity's profile (e.g., WebID), along with supported actions (follow, message, share), so users can engage seamlessly with contacts.

    **Status:** Not addressed by LWS 1.0: user interfaces are outside the protocol.  
    **Issues:** [#47](https://github.com/w3c/lws-ucs/issues/47), [#48](https://github.com/w3c/lws-ucs/issues/48)  
    **Stories:** WebID Profile Interaction

1.  <dfn id="req-resource-metadata">Resource Metadata</dfn> — The protocol shall allow any Entity that can read a Resource to also read its metadata, and shall allow authorized Entities to manage that metadata separately from the Resource's content. The protocol shall distinguish metadata maintained by the Storage from metadata provided by Entities, and shall prevent Entities from overwriting the former.

    **Status:** Supported.  
    **Issues:** [#94](https://github.com/w3c/lws-ucs/issues/94), [#87](https://github.com/w3c/lws-ucs/issues/87)  
    **Stories:** Resource Annotation, Generic Storage
