---
id: mad-specification-v01
title: Morphic Architecture Design — consolidated specification
status: inventor-confirmed
implementation_verified: false
updated: 2026-12-20
---
# Morphic Architecture Design (MAD)
MAD is an implementation-independent architectural model for constructing dynamically configurable systems through addressable resources, functional relationships, contextual transformation and independently administered ownership structures. Real Time Web (RTW) is a network application of MAD; Morph Space is its first implementation. MAD can also describe closed computational graphs, including prospective neural architectures; training and backpropagation are not established capabilities.

## Principles
The following names and conceptual formulations are approved by the inventor; implementation conformance must be verified separately.
- Deployment Independence: logical architecture is independent of physical execution placement.
- Vertical Administrative Independence: each layer has distinct ownership and authority, not necessarily independence from all other layers.
- Architectural Implementation Independence: replace layer implementations while preserving required semantics and interfaces.
- Identity–Resource Independence: identity is separate from owned resources.
- Authentication Provider Independence: token-based identity need not depend on a single provider.
- Delegated Intelligence: AI acts on behalf of authenticated users within their authority; intelligence does not confer ownership.
- Connection Protocol Independence: logical Ghost identity is independent of transport and physical connections.
- Client-defined Data Serialization: clients select XML or JSON independently of the service schema.
- Application Protocol Independence: service owners define message semantics.
- Runtime Architectural Evolution: configuration and relationships may change during operation without necessarily reconnecting clients.
- Temporal Independence: resources and relationships may exist before activation; functionality accumulates without requiring historical data accumulation.
- Ownership-driven Routing: native morphed delivery depends on common ownership and applicable relationships and permissions.
- Runtime Authorization Independence: authorization changes should take effect independently of connection lifetime (revocation implementation pending).
- Access Grant Persistence: ownership transfer does not implicitly revoke existing read grants.
- Non-persistent Communication: durable storage is not inherent; clients or services implement it separately.
- Decentralized Operational Responsibility: owners and clients manage their own reliability, reconnects and persistence.
- Execution Locality: transformations execute at the service's mapped processing location.
- Sparse Data Delivery: unpopulated elements are omitted in the current implementation; scripts may fill defined elements.
- Morphing Continuity: native linked transformations retain applicable morphing context; newly agent-generated messages do not automatically inherit it.
- Contextual State Isolation: internal identity tokens associate incoming tuples with user-specific state.
- Contextual State Expiration: incomplete state expires according to timeout.
- Element-driven Execution: schema element presence/value may initiate functionality through local agents or linked services.
- Semantic Compatibility: match resource meaning and units, not merely names; transformations can reconcile compatible representations.
- Live Architectural Development: construct and test within operational infrastructure using separate authorized namespaces; namespace naming alone is not a security boundary.
- Service Owner Observability: service owners receive copies of messages including intermediary transformations.
- Identity Abstraction: intermediary services do not automatically learn the user identity; application payloads may disclose it.

## Ghosts and ownership
A Ghost is a bijective in-memory representation of a logical endpoint across four independently administered layers: root domain/network, subdomain/operator, service/application, Ghost/data. Ghost 0 represents service ownership; allocated data GhostIDs begin at 1 in observed fresh services. A Ghost always has an owner; default data Ghost owner is the service owner. MapID is an alternate application-defined identifier (e.g. MAC or serial number), not authentication. Both identifiers may address the endpoint; native notation example `manufacturer.rootdomain.com/service/##42`.
Ownership transfer requires receiver approval, default timeout 24 hours configurable; unaccepted transfer reverts. Transfer of Ghost 0 transfers service and settings; domain transfer transfers control and associated configurations (services, schemas, scripts, links and Ghost resources). Do not assume subordinate independently held ownership rights are erased; verify exact transfer semantics. Root transfer also supported per inventor. Transfer is not cloning. Service owner may terminate Ghost connections and disable reception. Runtime ownership changes alter routing without requiring reconnect; exact pending-transfer privileges and upper-layer revocation remain open.

## Linking and morphing
Linking targets the primary data source from the secondary consumer service. Data flows in the opposite direction. Data schema elements can reference source elements (illustrative `@URI@`); command schemas are distinct, and commands are handled by connected agents in current implementation. Reciprocal links possible; original message does not return to origin; precise loop detection unknown. A service may provide contextual functionality without allocated data Ghosts. Ghost Morphing associates primary and secondary Ghosts along a linking relationship; secondary owner establishes it. Morphing and ownership are independent; native delivery requires common ownership, and stops/resumes when ownership diverges/reunites without re-morphing. Multiple associations can deliver messages to multiple owned Ghosts. MapID can help identify source Ghost for morphing. Exact authorization, removal and loop rules pending.

## PU and transformations
Normalizer (legacy preMasterScript/predicate) transforms incoming values into local context. Materializer (legacy masterScript) transforms downstream output without altering local client schema. Both use JavaScript with separate instances of the same `master` interface. Only values of predefined elements can be manipulated; scripts cannot add/remove schema elements. Confirmed methods: `master.getValueByElement(element)` and `master.updateValueOnElement(element,value)`. Full API and security restrictions pending. PU executes restricted scripts in memory at mapped service location; shared memory configurable across IPs. External links traverse network hops. No latency guarantee. Dedicated scripting language under evaluation.

Current stateless processing operates on individual messages. Planned stateful processing accumulates user-specific elements until transformation criteria are met, executes, distributes and consumes state. Next incoming message begins a new cycle; incomplete state expires. Contextual Assembly Delay is time spent waiting for criteria, distinct from network/processing latency. Agent-based state is possible today but newly generated messages do not automatically preserve original morph context. Stateful implementation planned for January 2027; not verified.

## Kernelization
Kernelization dynamically delivers executable program logic to a compatible endpoint and prepares it to receive Ghost data in the same connection, without prior application installation or reconnect. Kernelizer is the mechanism; legacy webjs is superseded terminology. Historical browser implementation delivers HTML with inline JS/CSS and `window.__WEBJS__.onMessage`; current replacement wire/API details need verification. Live replacement of already running code is not established. Temporary code may self-delete where supported. Normalizer, Materializer and Kernelizer renaming announced December 15, deployment intended December 16; release verification pending.

## Delivery and persistence
Offline clients normally miss messages; no durable buffering by default. Configurable last-state expiry and optional in-memory queue exist per inventor; limits and guarantees unknown. External DB clients can persist data. Messages may arrive out of order; source counters may help applications. Do not assume exactly-once, ordering, durable delivery or SLA. Schema changes may take effect on active connections; client compatibility remains application responsibility.

## Read access and identity
Ghost owner can grant non-transferable read-only endpoint access to any number of users (no prescribed limit). Reader authenticates with own credentials and knows GhostID/MapID. Grants do not propagate into reader's linking/morphing relationships, do not confer ownership/write rights, and survive ownership transfer. External processing after receipt is outside native access control. Service owner can terminate reader connections. Current revocation limitation: active reader continues receiving until disconnected; intended next release stops delivery immediately while preserving connection and resumes when regranted. Treat as security limitation until tested.
Synx Pass manages authentication, ownership and access across layers; regular consumers need not use architecture tools. Synx Pass issues global identity across current Morph Space network. Only Synx Pass supported currently; multiple authentication providers are intended next-version capability, not verified. `push_user` initializes root installation association with authentication system using setup auth token; user/domain already known. Not general consumer registration.

## Channels and observability (Q32)
Synx Categories are common BIOS API operation identifiers, normally headers for support/logging; user role determines permitted operations. Cat 1 String Request sends data; Cat 4 Channel Request receives via persistent connection. HTTPS POST request completes; HTTPS channel stays open until client disconnects or service owner terminates; client reconnects on failure. Secure WebSocket supports receive-only, bidirectional send/receive, collection, and persistent send-only. Cat 4 header may be omitted for WebSocket but recommended. Only HTTPS/WSS supported. Collection channel aggregates multiple owned Ghost streams via request parameters, an implementation extension NOT part of MAD; native aggregation uses contextual services and linking. Same user may connect multiple clients/protocols to same Ghost. All receive same messages; separate Ghosts required for independent distribution. Worker orchestration is future idea only.
Ghost 0 receives copy of transformed messages at intermediary services even without allocated data Ghosts. Service owner receives owner copy even when connected to specific Ghost; if also owner of Ghost 1, two identical messages may result from distinct roles. After giving away all data Ghosts, service owner can listen on Ghost 0. Intermediary does not automatically know sender identity unless payload includes it. Do not treat duplicate owner copies as transport error. Future delivery semantics may evolve.

## Semantic layer and discovery
Approved direction: RDF semantic model, JSON-LD publication, SHACL validation, MAD vocabulary; reuse relevant SOSA/SSN, WoT, QUDT, PROV-O, Schema.org; formal ontology pending. Semantic graph describes meaning and possible relationships; operational graph executes functional relationships. Micropage currently HTTP GET HTML description and data/command schemas; planned semantic publication of public elements only, private internal links remain private. Public description is not data authorization. No requirement for centralized RDF store. Never expose secrets from historical templates.
