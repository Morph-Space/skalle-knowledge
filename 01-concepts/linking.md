---

## id: concept-linking title: Linking and normalizing type: concept status: draft last\_verified: 2026-10-30 related\_tools: \[enable\_links, get\_domain\_resources\] related\_concepts: \[morphing, service\]

# Linking and normalizing

## In one sentence

A link is a service-level connection from one service to another; normalizing is transforming the linked data to fit the local data model.

## How it works

- Created with `enable_links` on the **source** service; the target goes in `links_xml` (see `03-formats/links-xml.md`).  
- Recorded on the source service as `linkedTo: {"PRODUCTION-DOMAIN/TTSERVICE": true}`.  
- The PDF says links are defined inside the data schema at element level, and a service can have several links.

## Rules and limits

- Confirmed: the target's `linkedFrom` stays `None` after linking. TODO: is that expected?  
- TODO: how to remove or deactivate a link (`<active>false</active>`?).  
- TODO: does data sent to the source actually reach the target, and in what form?

&nbsp;

The concept of linking and Normalizing in Real Time Web.&nbsp;

The linking is done at the application layer where one service provider (primary service) setup link against another service provider (secondary service) Data Schema. The basic linking is done by setting the link directly inside the data element of the primary Data Schema. The link itselves is done by using “@” sign in front and back of the uri to the secondary service data element. It is an element to element linking. Then the Normalization is an opportunity to add scripts to transform data from the secondary service to fit the local data structure. The main purpose of setting up a link is to always transform secondary data into local data structure so the data model is intact for anyone that is dependent on the primary service. EX. secondary service may use the “temperature” element in kelvin, while the primary service is using the “temp” element in celsius. The Normalization process is then an inline script that turns kelvin into celsius. In this case the script contains the math in doing this transformation.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

Linking in round trip:

If someone is trying to link in a loop. Let say service C is linking to service B then again is linking to service A then again is linking to service C, making a round trip infinite loop. Then the system will detect this so the message will never reach the final mile. Service C will not get his own message.&nbsp;

Linking works one way, but can be set up in both services to achieve full duplex.

&nbsp;

&nbsp;

Linking in Real Time Web is part of the application layer where a service owner (primary service) can link to another service (secondary service) owner data schema. The linking is done by element to element. The way is done is that you add the uri of the secondary service into the value of the local data element in your primary service schema. The primary service schema may look like this:

\<RTW\>

\<temperature\>@http\://subdomain.rootdomain.com/sensor/temp@\>/temperature\>

\</RTW\>

So this means that the value of [http\://subdomain.rootdomain.com/sensor/temp](http://subdomain.rootdomain.com/sensor/temp) element is linked to be the value of the local data element ”temperature”. It is up to the primary service owner to understand the value to be expected in the element. It is also the primary service owner to normalize the value to fit the local data element. Normalization is something the primary service owner is doing to be able to adjust any value to fit his local data schema. An example of normalization here would be if the secondary service element uses element value to be Kelvin and the primary service element is using celsius as the temperature value. In this case the primary service owner needs to perform normalization from Kelvin to Celsius so the local data schema is always intact. Normalization is an important concept in Real Time Web because it allows the local system to be intact and doesn't need to maintain integration against other systems.&nbsp;

The linking is only one direction. Data flows (in the data layer) from secondary service against the primary service. It is possible from the secondary service to link in the opposite way. Same process.&nbsp;

In scenarios where the service providers try to link in a loop. Like service A is linking service B, then service B is linking service C and service C is linking service A. Creating an infinite loop. The RTW network stack will only accept one round trip. So service A will not receive his initial message that he is sending to service C the second time.

Each service has two types of schemas. Data schema and command schema. Only data schema can perform linking against other data schemas.&nbsp;

The command schema is only used by service owners. (have to be a service owner in order to send a message to an agent ).&nbsp;

Command schema; this schema is used when a service likes to add a software agent to manage incoming messages. The incoming messages can only be sent from a service owner where a link has been established and is active. The software agent can define its own command and parameters. Typical use of a software agent is to manage command actions, typical turn on a switch, change properties and anything the service owners like to automate so the services that are linking against his service can perform actions. Typical in the example above is that the secondary service setup an agent to turn the sensor on and off.&nbsp;

In Real Time Web sending a message to a software agent that belongs to a service can only be done by a service owner that has established an active link against that service. If the link is not present between the services or the user has not been authenticated to own the primary service that is setting up the link, the message will not arrive to the software agent of the secondary service.

The difference between the data schema and the command schema is that the schema is to set up linking relationships that act on the data layer. (value on the element is consumer data) The command schema is controlled by the application owners and is a relationship in the application layer. (service owner to service owner to offer each other a method to change service properties and manage requests based on command and parameters the owner can define themselves ) Most of the service description and how the data schema and command schema has been structured is described in the service micropage. This contains a description of the service and is used by service owners to read and get knowledge about service offerings. This is how they find each other and perform linking relationships.

The service owner can get access to a copy of the data by connecting against his own service at ghostid=0. This has been reserved to identify the service ghost. The ghost 0 always gets a copy of the messages that go through the service. So it's practical for a software agent to connect against this ghost to get access to what data is flowing through his service. Ghostid=0 also gets incoming command messages.

&nbsp;