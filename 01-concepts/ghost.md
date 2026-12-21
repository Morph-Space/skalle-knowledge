---

## 

## 

## \#\# In one sentence

## 

## A Ghost is a bijective in-memory representation of a network

## endpoint across four independently administered layers of the

## communication stack, enabling direct peer-to-peer communication

## between heterogeneous resources without requiring

## application-specific middleware.

## 

## \#\# Why it exists

## 

## Communication between two network endpoints involves more than

## the transfer of data between a sender and a receiver.

## 

## Each endpoint consists of multiple vertical architectural

## layers, potentially controlled by different owners and

## implemented using different technologies.

## 

## These layers include:

## 

## \- The data layer, representing the user or resource that

## &nbsp;&nbsp;generates or consumes data.

## \- The application layer, representing the service logic

## &nbsp;&nbsp;and functionality.

## \- The system layer, representing the operating environment

## &nbsp;&nbsp;and network administration.

## \- The hardware layer, representing the underlying physical

## &nbsp;&nbsp;equipment and connectivity.

## 

## When two endpoints communicate, both endpoints must accommodate

## their respective vertical layers.

## 

## Traditional network architectures often introduce middleware

## to bridge differences between applications, operating systems,

## protocols, and hardware.

## 

## The Ghost provides a common architectural representation of

## the endpoint across these layers, reducing the need for

## application-specific middleware.

## 

## \#\# Architectural concept

## 

## Real Time Web distinguishes between two architectural dimensions:

## 

## \- Vertical: The representation, administration, ownership,

## &nbsp;&nbsp;and functionality of an individual endpoint across the

## &nbsp;&nbsp;four layers of the communication stack.

## 

## \- Horizontal: The communication and relationships between

## &nbsp;&nbsp;independently administered endpoints in the network.

## 

## The Ghost represents the vertical dimension of an endpoint,

## while Real Time Web enables horizontal peer-to-peer

## communication between endpoints.

## 

## A Ghost is an in-memory object whose role, properties, and

## configuration depend on the architectural layer in which

## it operates.

## 

## The Ghost is not an additional middleware layer. It is a

## common endpoint abstraction within the RTW architecture.

## 

## \#\# Heterogeneous communication

## 

## Two Ghosts may represent endpoints with entirely different:

## 

## \- Data owners.

## \- Application developers.

## \- Service providers.

## \- Operating systems.

## \- Network operators.

## \- Hardware manufacturers.

## \- Physical communication technologies.

## 

## These differences do not require the endpoints to share

## the same implementation or administrative ownership.

## 

## Synx Tools provides the mechanisms for establishing,

## configuring, and managing communication relationships

## between these heterogeneous endpoints.

## 

## \#\# Independent ownership

## 

## Each architectural layer may have its own owner and

## administrative responsibilities.

## 

## Ownership at one layer does not automatically grant

## ownership or administrative rights at another layer.

## 

## For example, ownership of a Ghost at the data layer can

## be transferred to another user without transferring

## ownership of the application logic.

## 

## This separation allows independent actors to participate

## in the same network while retaining control over their

## respective resources.

## 

## \#\# Architectural objective

## 

## The objective of the Ghost abstraction is to replace

## application-specific integration dependencies with a

## common, addressable, and configurable representation

## of network endpoints.

## 

## This enables communication relationships and network

## architectures to be established and modified dynamically,

## without requiring a new middleware implementation for

## every relationship between heterogeneous systems.

## 

## 

## 

## OLD backup:

## *id: concept-ghost title: Ghost type: concept status: draft last\_verified: 2026-10-30 related\_tools: \[add\_ghost, remove\_ghost, get\_ghost\_status, get\_resources, set\_map\_id, send\_data\] related\_concepts: \[service, morphing, linking\]*

# *Ghost*

## *In one sentence*

*A ghost is a bijective object representation of an endpoint, where the ghost role is to address the endpoint. The ghost can be one instance of a service, owned by a specific user, that provides data (source) to the address point.&nbsp;*

## *Why it exists*

*Every real or virtual thing (a sensor, a vehicle, a user) needs its own addressable place in a service. The ghost is that place.*

## *How it works*

- *Ghosts are added to a service in batches with `add_ghost` (parameter `quantity`).*  
- *Ghost IDs are integers starting at 1 per service (confirmed: 6 ghosts on `fleet` got IDs 1–6).*  
- *A ghost's address is `<DOMAIN>.<root>/<SERVICE>/<ID>`, e.g. `PRODUCTION-DOMAIN.CYTIX.CLOUD/FLEET/1`.*  
- *Data is sent to one ghost with `send_data` (JSON payload).*  
- *A ghost can be morphed onto a second service (see `morphing.md`).*

## *Rules and limits*

- *Ghost ID `0` in `remove_ghost` means "the whole service", not ghost zero.*  
- *TODO: maximum ghosts per service; are IDs reused after removal?*

## *How to check it*

*`get_ghost_status` returns `Linked To`, `Secondary Service`, `Read Access`, `Linked From`. `get_domain_resources` shows the ghost count per service in `instances`.*

&nbsp;

Addition:

## **6\. The fundamental architectural principle**

I think you have identified something that should eventually have its own concept file in Skalle's knowledge base, perhaps `vertical-horizontal-architecture.md`.

The distinction is:

| Vertical architecture | Horizontal architecture |
| :---- | :---- |
| Represents the endpoint | Connects endpoints |
| Layer-specific ownership | Distributed collaboration |
| Ghost configuration | Linking and morphing |
| Local functionality | Network functionality |
| Independent administration | Shared intelligence |

This distinction also provides a foundation for explaining how intelligence can be built **between endpoints rather than inside endpoints**.

The vertical architecture allows each participant to retain ownership and control over its resources. The horizontal architecture allows those independently owned resources to be composed into something more intelligent.

A possible overarching architectural statement for Real Time Web would therefore be:

> Real Time Web separates the vertical ownership and implementation of network resources from the horizontal composition of functionality and intelligence.

I would consider this one of the core design principles of RTW.

I have used *Data*, *Application*, *System* and *Hardware* as provisional names for the four layers. We should establish their formal names and precise responsibilities before marking this documentation as verified. I have also deliberately distinguished removing application-specific middleware from removing the underlying networking infrastructure, since the latter is still necessary to transport data.

&nbsp;