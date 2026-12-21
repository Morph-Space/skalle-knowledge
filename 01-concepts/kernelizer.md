---

## 

## \---

## id: concept-kernelizer

## title: Kernelizer

## type: concept

## status: draft

## last\_verified: 2026-11-20

## related\_tools: \[create\_service, update\_service\]

## related\_concepts: \[service, ghost, micropage, webjs, morphing, linking\]

## related\_formats: \[format-kernelizer\]

## \---

## 

## \# Kernelizer

## 

## \#\# In one sentence

## 

## Kernelization is the process of dynamically transferring and

## executing program logic at a network endpoint, enabling the

## endpoint to become operational and receive its associated

## Ghost's data stream within the same connection, without prior

## application installation, restart, or reconnection.

## 

## \#\# Terminology

## 

## \- Kernelizer: The mechanism responsible for receiving,

## &nbsp;&nbsp;initializing, and executing program logic at an endpoint.

## \- Kernelization: The process of dynamically provisioning

## &nbsp;&nbsp;executable functionality at an endpoint.

## \- Kernel: The executable program logic delivered to an

## &nbsp;&nbsp;endpoint. This is not an operating system kernel.

## \- Empty client: An endpoint equipped with the runtime

## &nbsp;&nbsp;capabilities required for kernelization, but without

## &nbsp;&nbsp;preinstalled application-specific logic.

## 

## \#\# Why it exists

## 

## Traditional application architectures require software to be

## developed, packaged, distributed, installed, and initialized

## before an endpoint can participate in a particular application.

## 

## This creates dependencies between software distribution,

## hardware deployment, application development, and network

## configuration.

## 

## Real Time Web separates these dependencies.

## 

## The Kernelizer enables an endpoint to receive its application

## logic dynamically as part of establishing communication with

## the network.

## 

## Program initialization and the reception of live data take

## place within the same connection and operation.

## 

## The endpoint does not need to restart or reconnect after

## receiving its program.

## 

## This allows application functionality to be provisioned when

## and where it is needed, rather than being permanently installed

## in advance.

## 

## \#\# Architectural concept

## 

## Kernelization separates the existence of a network endpoint

## from the application functionality it performs.

## 

## An endpoint may exist as an addressable network resource

## before its application-specific functionality has been defined.

## 

## The Ghost provides the addressable representation of the

## endpoint, while the Kernelizer enables executable functionality

## to be delivered to it.

## 

## Program logic can originate from an existing service or be

## constructed dynamically by an AI agent at runtime.

## 

## Once received, the program initializes itself within the

## client's supported execution environment and becomes ready

## to process the data stream associated with its Ghost.

## 

## The connection used to deliver the program is also used

## to deliver the subsequent data stream.

## 

## Kernelization is therefore part of the communication

## architecture, rather than a separate software deployment

## process.

## 

## \#\# How kernelization works

## 

## The general kernelization sequence is:

## 

## 1\. An endpoint establishes a connection to Real Time Web.

## 2\. The program logic is selected or generated for the

## &nbsp;&nbsp;&nbsp;intended application.

## 3\. The program is transferred to the endpoint.

## 4\. The Kernelizer initializes and executes the program.

## 5\. The program becomes ready to receive data associated

## &nbsp;&nbsp;&nbsp;with its Ghost.

## 6\. The endpoint receives and processes live data through

## &nbsp;&nbsp;&nbsp;the existing connection.

## 

## Program delivery, initialization, and data reception are

## performed as part of the same communication operation.

## 

## No application-specific installation, device restart,

## or additional connection is required between program

## initialization and data reception.

## 

## The endpoint must already support the runtime and execution

## environment required by the delivered program.

## 

## \#\# Runtime-generated applications

## 

## Program logic does not need to exist as a previously

## developed or permanently hosted application.

## 

## An AI agent may generate application logic dynamically,

## based on:

## 

## \- The task to be performed.

## \- Available network resources.

## \- Available data sources.

## \- The capabilities of the target endpoint.

## \- The local operating environment.

## \- Ownership and access permissions.

## \- The requirements of the user.

## 

## The generated program can then be delivered to a compatible

## endpoint through kernelization.

## 

## This removes the requirement for a dedicated application

## server containing a preinstalled version of every program.

## 

## Existing services, data sources, and network relationships

## can be combined with dynamically generated program logic

## to create applications at runtime.

## 

## \#\# Temporary execution and storage optimization

## 

## An endpoint does not necessarily need to retain the program

## after execution.

## 

## Where supported by the execution environment, program logic

## can be loaded into memory, executed, and discarded when it

## is no longer needed.

## 

## This enables temporary applications and reduces the need

## for permanent application storage.

## 

## This is particularly relevant for:

## 

## \- Satellites.

## \- Embedded systems.

## \- Resource-constrained IoT devices.

## \- Autonomous vehicles.

## \- Remote sensors and actuators.

## \- Devices performing temporary or specialized tasks.

## 

## For example, a satellite may receive a program for a specific

## measurement task, execute the program, transmit its results,

## and discard the program when the task is completed.

## 

## The same endpoint can subsequently receive a different

## program without requiring permanent installation of every

## application it may perform during its operational lifetime.

## 

## This is an architectural use case. Support for temporary

## execution and program removal depends on the target runtime.

## 

## \#\# Hardware and application independence

## 

## Kernelization enables hardware manufacturing and application

## development to take place independently.

## 

## An IoT manufacturer can produce and distribute compatible

## sensors, actuators, and other devices without defining every

## application in which those devices will eventually participate.

## 

## Application functionality can be introduced after the

## hardware has been manufactured, distributed, and installed.

## 

## Different owners and service providers may contribute

## functionality at different layers of the RTW communication

## stack, subject to their respective ownership and permissions.

## 

## For example:

## 

## \- A manufacturer provides the hardware and its capabilities.

## \- A system provider supplies the execution environment.

## \- An application provider develops specialized functionality.

## \- A resource owner determines how the device and its data

## &nbsp;&nbsp;are used within a local application.

## 

## Kernelization enables these independently administered

## resources and capabilities to participate in applications

## constructed after the hardware has been deployed.

## 

## The same hardware may therefore be used for different

## purposes throughout its operational lifetime.

## 

## \#\# AI agents and autonomous network development

## 

## Kernelization provides AI agents with a common architectural

## mechanism for delivering executable functionality to

## compatible network endpoints.

## 

## Instead of being limited to invoking predefined APIs or

## interacting with previously installed applications, an

## authorized AI agent can construct new program logic and

## deliver it to an endpoint for execution.

## 

## This enables AI agents to participate in:

## 

## \- Runtime application development.

## \- Dynamic configuration of network resources.

## \- Composition of distributed intelligence.

## \- Adaptation of device functionality.

## \- Creation of task-specific applications.

## \- Coordination of robots, drones, and IoT equipment.

## 

## The objective is to simplify the development of heterogeneous

## machine networks by providing a common mechanism for

## provisioning application functionality.

## 

## This does not imply that the same executable program can

## run on every type of hardware.

## 

## Generated programs must remain compatible with the execution

## environment, available resources, and capabilities of the

## target endpoint.

## 

## \#\# Relationship to the Ghost

## 

## The Ghost and the Kernelizer have complementary architectural

## responsibilities.

## 

## The Ghost provides the addressable representation of a

## network endpoint across the communication stack.

## 

## The Kernelizer provides the mechanism through which

## executable functionality can be delivered to the endpoint.

## 

## The Ghost's data channel provides the live data consumed

## by the executing program.

## 

## Ownership and delegated permissions determine who is

## authorized to configure the endpoint, provide application

## logic, access data, and interact with its functionality.

## 

## Kernelization does not, by itself, transfer ownership of

## a Ghost, service, domain, or underlying hardware.

## 

## \#\# Current implementation: webjs

## 

## The browser-based Kernelizer is an implementation of the

## general kernelization concept.

## 

## In this implementation, the service's webjs field contains

## the executable application, including its user interface

## and client-side program logic.

## 

## The browser provides the execution environment.

## 

## \#\#\# How it works

## 

## 1\. The service holds its application in the webjs field:

## &nbsp;&nbsp;&nbsp;one string of HTML containing inline CSS and an inline

## &nbsp;&nbsp;&nbsp;\<script\> element.

## 

## 2\. An empty browser client connects and receives the webjs

## &nbsp;&nbsp;&nbsp;associated with the service.

## 

## 3\. The program initializes itself in the browser.

## 

## 4\. The script registers window.\_\_WEBJS\_\_.onMessage(msg).

## 

## 5\. The platform calls onMessage for incoming messages on

## &nbsp;&nbsp;&nbsp;the Data Channel.

## 

## 6\. Data fields are available in msg.rtw\[0\], or in msg itself,

## &nbsp;&nbsp;&nbsp;according to the documented message format.

## 

## 7\. The application processes incoming data and updates

## &nbsp;&nbsp;&nbsp;its functionality or user interface accordingly.

## 

## Program initialization and subsequent data reception

## take place within the same connection.

## 

## See 03-formats/kernelizer.md for the webjs format and

## implementation details.

## 

## \#\# Updating an application

## 

## The webjs associated with a service can be changed using

## update\_service.

## 

## A subsequent connection loads the updated program.

## 

## The behavior of already connected clients when webjs is

## updated has not yet been verified.

## 

## Do not assume that an existing running program is

## automatically replaced without reconnecting.

## 

## Initial kernelization and replacement of an already

## executing program are separate lifecycle operations.

## 

## \#\# Rules and limits

## 

## \#\#\# General architectural rules

## 

## \- Kernelization requires a compatible execution environment.

## \- Program logic must be compatible with the capabilities

## &nbsp;&nbsp;of the target endpoint.

## \- Program delivery does not imply permission to execute

## &nbsp;&nbsp;arbitrary functionality.

## \- Kernelization does not bypass ownership or access rights.

## \- Kernelization does not transfer ownership of the endpoint.

## \- Program persistence depends on the execution environment.

## \- Program delivery and initial data reception occur within

## &nbsp;&nbsp;the same connection.

## 

## \#\#\# Current webjs implementation

## 

## \- Everything must be inline: no external libraries,

## &nbsp;&nbsp;images, or fonts. (Confirmed)

## \- Runs in mobile and desktop browsers. (Confirmed)

## \- The platform does not store application data.

## \- A client that reloads starts empty and receives new

## &nbsp;&nbsp;messages.

## \- Required application state must be included in incoming

## &nbsp;&nbsp;messages or maintained by an appropriate client or

## &nbsp;&nbsp;external state provider.

## \- Client-side logic can be inspected and modified by

## &nbsp;&nbsp;the user.

## \- Security-sensitive decisions must not rely solely on

## &nbsp;&nbsp;untrusted client-side execution.

## \- The role of masterScript in trusted processing remains

## &nbsp;&nbsp;unconfirmed.

## 

## \#\# Security and execution boundaries

## 

## Kernelization involves the delivery and execution of

## program logic at a network endpoint.

## 

## An implementation must therefore distinguish between:

## 

## \- Permission to connect to an endpoint.

## \- Permission to access its data.

## \- Permission to provide executable program logic.

## \- Permission to execute specific device functionality.

## \- Permission to modify or replace existing functionality.

## 

## These permissions must not be assumed to be equivalent.

## 

## Execution restrictions, resource limits, program validation,

## and isolation mechanisms depend on the target runtime.

## 

## For physical devices, safety-critical constraints must

## remain enforceable independently of dynamically delivered

## application logic.

## 

## The specific security mechanisms implemented by RTW must

## be documented separately.

## 

## \#\# How it relates to other concepts

## 

## \- Service: Provides or references application functionality

## &nbsp;&nbsp;that can be delivered to an endpoint.

## \- Ghost: Provides the addressable representation of the

## &nbsp;&nbsp;endpoint.

## \- Data Channel: Delivers live data to the executing program.

## \- webjs: The program format used by the browser-based

## &nbsp;&nbsp;Kernelizer implementation.

## \- Micropage: A separate HTML page presenting information

## &nbsp;&nbsp;about a service.

## \- Linking: Establishes relationships between network

## &nbsp;&nbsp;resources.

## \- Morphing: Transforms data into contexts that can be

## &nbsp;&nbsp;consumed by an executing application.

## \- cmdXML: May provide a mechanism for sending actions

## &nbsp;&nbsp;from the application. (Unconfirmed)

## 

## \#\# Example: Live telemetry application

## 

## 1\. Create a service using create\_service with a schema

## &nbsp;&nbsp;&nbsp;containing speed, distance, and heartrate.

## 

## 2\. Provide webjs that registers onMessage and updates

## &nbsp;&nbsp;&nbsp;the corresponding user interface elements.

## 

## 3\. Open the application through the Kernelizer.

## 

## 4\. The client receives and executes the program.

## 

## 5\. Send data to Ghost 1 using send\_data:

## 

## &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{"speed": 32.5, "distance": 4.2, "heartrate": 150}

## 

## 6\. The application receives the data through its existing

## &nbsp;&nbsp;&nbsp;connection and updates the user interface.

## 

## 7\. Change the application's webjs using update\_service.

## 

## 8\. A subsequent connection receives the updated program.

## 

## See 03-formats/kernelizer.md for the complete example.

## 

## \#\# Example: AI-generated device functionality

## 

## This example illustrates the architectural objective

## of kernelization beyond the browser implementation.

## 

## A compatible device is installed with a generic runtime

## but without application-specific logic.

## 

## An authorized AI agent receives a task requiring the

## device to process temperature and humidity measurements.

## 

## The agent generates a program based on the device's

## capabilities and the requirements of the task.

## 

## The program is delivered to the endpoint through

## kernelization.

## 

## The endpoint initializes the program and begins processing

## live measurements associated with its Ghost.

## 

## When the task is completed, the program may be discarded,

## provided that the execution environment supports this.

## 

## The device remains available for subsequent applications.

## 

## \#\# How to check it

## 

## For the current browser implementation:

## 

## \- Open the application and confirm that the UI renders.

## \- Confirm that no external resources are required.

## \- Send a message using send\_data.

## \- Confirm that onMessage is called and that the application

## &nbsp;&nbsp;processes the received data.

## \- Verify that the initial program delivery and subsequent

## &nbsp;&nbsp;data reception use the same connection.

## \- Update webjs and confirm that a subsequent connection

## &nbsp;&nbsp;receives the updated program.

## 

## TODO: Identify the read tool that returns a service's

## current webjs.

## 

## \#\# Common misconceptions

## 

## \- The Kernelizer is not an operating system kernel.

## \- Kernelization is not limited to rendering user interfaces.

## \- Kernelization is not limited conceptually to web browsers.

## \- An empty client is not a device without firmware or

## &nbsp;&nbsp;an execution environment.

## \- Kernelization does not require a dedicated application

## &nbsp;&nbsp;server for every generated program.

## \- Kernelization does not eliminate the need for compatible

## &nbsp;&nbsp;hardware and runtime environments.

## \- Receiving executable logic does not imply unrestricted

## &nbsp;&nbsp;execution permissions.

## \- A Ghost and a Kernelizer are not the same architectural

## &nbsp;&nbsp;concept.

## 

## \#\# Open questions (TODO)

## 

## \#\#\# Browser implementation

## 

## \- The URL that opens an application through the Kernelizer

## &nbsp;&nbsp;(questions doc Q1.3).

## \- How webjs sends data or commands to a Ghost

## &nbsp;&nbsp;(Q1.2 and Q3.7).

## \- How webjs identifies the current user or player

## &nbsp;&nbsp;(Q5.1-Q5.4).

## \- Maximum webjs size.

## \- Debugging mechanisms and log locations (Q6.1-Q6.3).

## \- Behavior when webjs is updated during an active connection.

## 

## \#\#\# General architecture

## 

## \- Supported execution environments beyond web browsers.

## \- Supported executable program formats.

## \- Program lifecycle and termination mechanisms.

## \- Temporary execution and program removal mechanisms.

## \- Runtime replacement of an executing program.

## \- How program readiness is established before data delivery.

## \- How incoming data is handled during program initialization.

## \- Program authentication and execution authorization.

## \- Isolation and resource allocation mechanisms.

## \- Hardware capability discovery.

## \- Failure handling and recovery.

## \- Ownership and configuration rights for kernelization

## &nbsp;&nbsp;at each of the four architectural layers.

## 

## \#\# Sources

## 

## \- MorphSpace knowledge base (20 November 2026).

## \- Inventor answers in the questions document.

## \- glossary.md.

## \- Inventor's architectural description (30 November 2026).

## 

## 

## Old backup:

## 

## id: concept-kernelizer title: Kernelizer type: concept status: draft                     \# Kernelizer itself is Documented; webjs details are Confirmed by the inventor last\_verified: 2026-11-20 related\_tools: \[create\_service, update\_service\] related\_concepts: \[service, ghost, micropage, webjs\] related\_formats: \[format-kernelizer\]

# Kernelizer

## In one sentence

The Kernelizer is an empty client that downloads and runs its program (the service's `webjs`) from the network when it connects.

## Why it exists

It removes app deployment. The app's UI is stored on the service and sent to the client at connect time, so publishing a change is just updating the service; there is nothing to build, install or ship to users.

## How it works

1. The service holds its UI in the `webjs` field: one string of HTML with inline CSS and an inline `<script>` (see `03-formats/kernelizer.md`).  
2. A user opens the app; the empty client (Kernelizer) connects and receives that `webjs`.  
3. The script registers `window.__WEBJS__.onMessage(msg)`.  
4. The platform calls `onMessage` for every incoming message on the Data Channel; data fields are in `msg.rtw[0]` (or in `msg` itself).  
5. To change the app, call `update_service` with new `webjs`; the next connect loads it.

## Rules and limits

- Everything must be inline: no external libraries, images or fonts. (Confirmed)  
- Runs in mobile and desktop browsers. (Confirmed)  
- The platform does not store data. A client that reloads starts empty and only sees new messages, so any state (e.g. a game board) must travel in each message or be kept by clients.  
- Logic in `webjs` runs in the browser and can be modified by the user; anything that must be trusted needs platform-side processing (masterScript, unconfirmed).  
- Unclear: the URL a user opens to start an app.  
- Unclear: how `webjs` sends data or commands back to a ghost.

## How it relates to other concepts

- **Service:** the Kernelizer loads one service's `webjs`.  
- **Ghost / Data Channel:** messages sent to ghosts with `send_data` arrive in `onMessage`.  
- **Micropage:** a separate HTML page that shows information about a service.  
- **cmdXML:** may be the intended way for a UI to send actions (unconfirmed).

## Example

1. `create_service` with a schema containing `speed`, `distance`, `heartrate`, and a `webjs` that registers `onMessage` and updates elements by ID (full example in `03-formats/kernelizer.md`).  
2. Open the app through the Kernelizer (URL TODO).  
3. `send_data` to ghost 1 with `{"speed": 32.5, "distance": 4.2, "heartrate": 150}`; the page updates live.  
4. `update_service` with changed `webjs`; reconnect to see the new UI.

## How to check it

- Open the app and confirm the UI renders with no network errors for external resources.  
- Send a message with `send_data` and confirm the values appear (i.e. `onMessage` fired).  
- TODO: which read tool shows a service's current `webjs`.

## Open questions (TODO)

- The URL that opens an app through the Kernelizer (questions doc Q1.3, pending).  
- How `webjs` sends data or commands to a ghost (next to Q1.2 and Q3.7).  
- How `webjs` knows the current user / player identity (Q5.1–Q5.4).  
- Size limit of `webjs`; how to debug it and where logs go (Q6.1–Q6.3).

Sources: MorphSpace knowledge base (20 Nov 2026), inventor answers in the questions doc, `glossary.md`.