---
title: "Architectural Principles for Constellation Networks"
abbrev: "Constellation Networks"
category: info

docname: draft-piraux-space-constellation-networks-latest
submissiontype: IRTF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
area: "IRTF"
workgroup: "Systems and Protocol Aspects for Circumstellar Environments"
keyword:
venue:
  group: "Systems and Protocol Aspects for Circumstellar Environments"
  type: "Research Group"
  mail: "space@irtf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/space/"
  github: "mpiraux/draft-piraux-space-constellation-networks"
  latest: "https://mpiraux.github.io/draft-piraux-space-constellation-networks/draft-piraux-space-constellation-networks.html"

author:
 -
    fullname: "Maxime Piraux"
    organization: Aerospacelab
    email: "maxime.piraux@aerospacelab.com"

normative:
  BCP220:
  RFC1812:
  RFC2474:
  RFC3168:
  RFC4443:
  RFC4594:
  RFC7950:
  RFC9543:

informative:
  TS38401:
    title: "NG-RAN; Architecture description"
    target: https://portal.3gpp.org/desktopmodules/Specifications/SpecificationDetails.aspx?specificationId=3219
    author:
      org: 3GPP
    date: 2026-06
    seriesinfo:
      3GPP TS: 38.401
    refcontent: "Release 19, Version 19.3.0"
  DVB-C107:
    title: "Commercial Requirements for the use of DVB-RCS2 in Geostationary and Non-Geostationary Systems"
    author:
      - org: DVB Project
    date: 2023-07
    seriesinfo:
      DVB BlueBook: C107
    target: https://dvb.org/wp-content/uploads/2023/07/C107_Commercial-Requirements-for-the-use-of-DVB-RCS2-in-Geostationary-and-Non-Geostationary-Systems.pdf
  I-D.piraux-space-constellation-code:
  I-D.ietf-tvr-schedule-yang:
  I-D.ietf-tiptop-ip-architecture:
  RFC4364:
  RFC4655:
  RFC5127:
  RFC5308:
  RFC5340:
  RFC5880:
  RFC6241:
  RFC7432:
  RFC7471:
  RFC8040:
  RFC8402:
  RFC8570:
  RFC8641:
  RFC8762:
  RFC9197:
  RFC9252:
  RFC9256:
  RFC9341:
  RFC9350:
  RFC9657:
  RFC9717:
  RFC9889:

...

--- abstract

Satellite constellations are now networks, connecting space and ground, and built from the components of a diverse ecosystem of organisations.
These networks are used to connect IP applications to IP networks on Earth.
However, how their traffic should be forwarded through space is still an open question.

This document argues that these constellation networks should converge with terrestrial IP networks, reusing and adapting existing IETF protocols, and proposes three architectural principles to guide the evaluation, adaptation or extension of IETF technologies for them.

--- middle

# Introduction {#intro}

Satellite constellations have evolved from non-terrestrial access networks towards constellation networks. They are now networks in their own right, spanning space and ground, to deliver advanced telecommunications services.

This has been made possible by recent advances in free-space optical communications, enabling high-speed inter-satellite links, and by the development of regenerative payloads, which decode and process the RF signals from users onboard to deliver satellite services through the constellation.

Despite the significant press dedicated to large commercial constellations built by vertically-integrated companies, satellite constellations are the result of a large ecosystem of entities, building different components and services that co-operate within a constellation.
This cooperation benefits from common standards, in which the IETF has a role to play.

Satellite constellations have unique characteristics and their detailed description is outside of the scope of this document. Instead, this document leverages {{I-D.piraux-space-constellation-code}}, which describes their physical structure, to consider their network layer.

Constellation networks are used for IP applications and to connect to IP networks.
For instance, 3GPP defined the Radio Access Network and Core for 5G Non-Terrestrial Networks (NTN), describing through which interfaces they will exchange user, control and management traffic, but left open how they will be transported.
These 3GPP 5G interfaces are built on top of IP.
Ground stations connecting to satellite constellations are attached to IP networks to deliver their services.

Considering this context, this document argues that constellation networks should converge with terrestrial IP networks and evaluate, adapt or extend IETF technologies.
It proposes three key architectural principles in this perspective.

This document is not the first endeavour tied to constellation networks.
The TVR WG addresses the representation and exchange of time-variant information in IETF protocols.
This may serve as an input to realise the service constellation networks should offer following the principles in this document.
The TIPTOP WG extends IP for end-to-end use cases in deep-space networks.
It explicitly excludes Earth constellations.
This document fills this gap by only considering the networks formed by such constellations.

The rest of this document is structured as follows.
{{constellation-networks}} introduces Constellation Networks, gives an overview of the insides of a satellite and briefly describes their use cases.
{{architectural-principles}} proposes three key principles for architectures of Constellation Networks.
{{related-work}} positions this document with respect to other works within the IETF and IRTF.
{{security-considerations}} discusses the security considerations that follow from the principles described in this document.
{{open-questions}} concludes this document with open questions and possible next steps within the SPACE RG.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

# Constellation Networks

A constellation network spans three networks as illustrated by {{fig-constellation-network}}.
First, an Access Network enables a User Terminal (UT) to connect to the constellation.
This is realised by the establishment of a Service Link between a satellite and UT to exchange traffic.
Then, the UT traffic is forwarded over a Space Network consisting of the different interconnected satellites.
Finally, the UT traffic is sent back to the Ground Network via the Feeder Link, which connects a satellite to a ground station.
A ground station is usually colocated with the infrastructure required to deliver the service.
In the case of Internet broadband access, this can be a Point-of-Presence (PoP) connecting to the Internet.

~~~~
 Access Network |         Space Network        |    Ground Network
                |                              |
  UT <------ Service ---> *---*---*---* <--- Feeder --> Ground --- PoP
              Link        :   :   :   :       Link      Station
                |         *---*---*---*        |
                |                              |
~~~~
{: #fig-constellation-network artwork-align="center" title="A constellation network"}

In this reference model, a satellite sits simultaneously at the boundaries of every network.
It hosts different units that participate in one or several networks, as illustrated in {{fig-satellite-internals}}.
The heart of a satellite consists of a Router enabling forwarding between the different networks.
On the left-hand side, Access units realise the Service Link and are IP endpoints.
Other onboard units, involved in management, satellite platform operations, or other mission goals, are also IP endpoints connected inside the satellite.
On the right-hand side, Optical Communication Terminals (OCTs) enable Inter-Satellite Links (ISLs) within the Space Network.
They often are presented to the Satellite Router as Ethernet interfaces.
Feeder modems are similar to OCTs and enable the Feeder Links to the ground stations.

~~~~
Access    +--------------------------------------------+
 Network  |                  Satellite                 |  Space Network
          | +---------+    +-----------+    +--------+ |
Service <===| Access  |----|           |----|  OCT   |====> Inter-sat.
Link      | |  units  |    |           |    +--------+ |    Link
          | | IP Hosts|    |           |    +--------+ |
          | +---------+    | Satellite |----|  OCT   |====> Inter-sat.
          | +---------+    | IP Router |    +--------+ |    Link
          | | Onboard |----|           |        :      | - - - - - - - -
          | |  units  |    |           |    +--------+ |
          | | IP Hosts|    |           |----| Feeder |====> Feeder
          | +---------+    +-----------+    | Modem  | |    Link
          |                                 +--------+ |
          +--------------------------------------------+  Ground Network
~~~~
{: #fig-satellite-internals artwork-align="center" title="Network view of a satellite"}

Constellation networks are increasingly built from components and services supplied by different organisations.
Manufacturers may build satellites of a constellation from a mix of in-house and sourced units.
Ground operators build ground stations consisting of different equipment, often including terrestrial routers.
Service providers may then operate a constellation to serve their customers.
This diverse ecosystem exists to build constellations for several use cases.

## Use Cases

The proposed reference model is relevant for many use cases centred around constellation networks.

In 5G NTN, Access units consist of a part or the entirety of a gNB.
Units are then connected to the rest of the Radio Access Network (RAN) and/or 5G Core through the Space Network, acting as what 3GPP refers to as midhaul and backhaul networks {{TS38401}}.
Interfaces within and between the RAN and 5G Core are based on IP.

Another use case is broadband Internet access based on DVB for both Service and Feeder Links.
In this case, while the DVB Project anticipates constellations with ISL and routing in its requirements {{DVB-C107}},
it has not yet defined how DVB user traffic should be conveyed through the Space Network.
It is likely that solutions will include routing via IP networks.

Since constellations provide significant Earth coverage, they may also offer backhaul capacity for terrestrial IP networks.
They may offer IP transit to enterprise, maritime, aviation and remote sites.

Other use cases include transporting Earth-observation and other mission data, acquired onboard or by connecting to other satellites.
In this case, offering an IP-based service simplifies both the development of applications on endpoints, and the interface to other terrestrial networks.

# Architectural Principles

This document proposes three architectural principles for constellation networks derived from the use cases of {{use-cases}}.
They are intended as guidance when evaluating, adapting or extending IETF protocols to address the specificities of constellation networks.

The first two principles apply to the Space Network while the third spans the entire constellation network.

## The Space Network offers an IP forwarding service {#ip-forwarding}

The Space Network connecting the Access Network to the Ground Network should offer an IP forwarding service.
Since the Access units and other onboard units are IP endpoints, providing them with such service eases the integration of their applications and their interface with other networks.

This document considers an IP forwarding service with the following
properties:

Reachability:
: IP packets are delivered between the endpoints attached to the Space Network, subject to the policies of the constellation operator.
  Endpoints and adjacent networks attach to the Space Network using standard IP mechanisms.

Differentiated treatment:
: IP packets receive a forwarding treatment based on their DSCP {{RFC2474}}, using common service classes {{RFC4594}} {{RFC5127}}.

Transparency:
: Routers generate ICMP messages {{RFC4443}} and preserve ECN markings {{RFC3168}}, so that endpoints can perform path MTU discovery, congestion control and diagnostics.
  The offered path MTU remains stable.

Routers of the Space Network are expected to follow {{BCP220}}, and {{RFC1812}} where IPv4 is forwarded.

Adopting this principle is aligned with the increasing convergence of terrestrial networks towards IP-native architectures.
It enables a common IP forwarding service for all use cases of {{use-cases}}, while specific needs can be addressed by additional IP mechanisms on top.
With this model, several decisions in a constellation network are naturally made at the IP layer.
Selecting the Feeder Link becomes a routing decision.
Traffic between onboard units can be forwarded in the Space Network without reaching the ground.
End-to-end diagnostics and measurements can be performed through the different elements taking part in IP forwarding.

## The Space Network relies on hybrid control {#hybrid-control}

The Space Network should rely on distributed control protocols to provide the IP forwarding service of {{ip-forwarding}}.
Centralised computation can complement them to optimise the use of the Space Network, but the IP forwarding service should not depend on it.

This document considers a control plane with the following
properties:

Routing:
: Routers run a link-state routing protocol, such as IS-IS
  {{RFC5308}} or OSPFv3 {{RFC5340}}, and compute routes from the
  topology they observe.

Failure detection:
: Routers locally detect links that fail or are not established, for
  instance using BFD {{RFC5880}}, and re-compute paths accordingly.

Traffic Engineering:
: Measured link properties, such as delay and loss, can be advertised in
  the routing protocol {{RFC8570}} {{RFC7471}}. They may be used for
  distributed path computation {{RFC9350}} or by a path computation
  element {{RFC4655}} steering traffic with Segment Routing {{RFC8402}} {{RFC9256}}.

Graceful degradation:
: When a centralised controller is unreachable, the Space Network
  keeps forwarding traffic along the routes computed by the
  distributed protocols.

The topology of the Space Network is only partly predictable.
While the possibility of links follows from orbital mechanics, the links actually established may deviate due to acquisition failures, weather and other faults.
Detecting and reacting to these deviations is thus needed, and distributed protocols natively provide a solution.

By connecting through the Space Network, a controller located on the ground can provide additional policies for Traffic Engineering.
This model mirrors terrestrial networks, which combine distributed routing with centralised optimisation, and keeps their tools applicable.

Distributed protocols and standard interfaces may also better suit constellation networks built from components of different suppliers, diminishing the need for a single controller spanning all of them.

Predicted information, as considered by TVR {{RFC9657}} {{I-D.ietf-tvr-schedule-yang}}, can complement this model as an input to distributed or centralised computation.

## Constellation Networks reuse the tools of terrestrial IP networks

Solutions for constellation networks should preserve the applicability of the tools used in terrestrial networks.
These tools apply within the Space Network as well as across its boundaries with the Access and Ground Networks.
The mechanisms listed below illustrate some of these tools.

Network slicing:
: Network slices have been defined for networks built from IETF technologies {{RFC9543}}, including their realisation for the transport network of 5G {{RFC9889}}.
  In 5G NTN, the Space Network becomes part of this transport network.
  As a result, the same framework should be applicable to constellation networks such that they can be implemented end to end.

Virtual private networks:
: Multiple tenants may share the Space Network and require their traffic to be kept isolated.
  This could be realised using BGP/MPLS IP VPNs {{RFC4364}}, EVPN {{RFC7432}} or SRv6 {{RFC9252}}.

OAM:
: Beyond liveness detection, operators can measure performance actively {{RFC8762}}, or with hybrid methods such as in-situ OAM {{RFC9197}} and alternate marking {{RFC9341}}.

Management:
: Routers are configured and monitored using YANG {{RFC7950}} data models, through NETCONF {{RFC6241}} or RESTCONF {{RFC8040}}, with telemetry streamed using YANG-Push {{RFC8641}}.

Adopting these tools allows operators to leverage their existing workforce, operational practices and management systems.
It allows constellation networks to build on equipment and software from the terrestrial market, and adapt them to the space environment, rather than requiring specific implementations.
It also enables end-to-end services spanning terrestrial and constellation networks.

# Related Work

There are several efforts within the IETF to address problems related to communications in space.
This section further describes how this document complements and relates to other Working Groups and documents.

The DTN WG considers environments with long delays and/or intermittent connectivity.
Although the per-hop latency in satellite constellations is driven by distance, which usually increases with altitude, the delay from ingress to egress of a satellite constellation is usually within the same order of magnitude as on Earth.
Satellite constellations are usually engineered to provide constant connectivity, given that they complement terrestrial networks, and thus do not require solutions like DTN.

The TVR WG is chartered to define data models representing time-based scheduled changes to a network.
These models are meant to be general and control-plane agnostic to accommodate different types of networks, including non-terrestrial networks.
This document addresses the question of the service that constellation networks offer and gives guidance on their architecture.
Scheduled information as defined by TVR could serve as an input to realise this architecture.

The TIPTOP WG focuses on documenting recommendations for the use of IP in deep space, in order to establish end-to-end IP communications to Earth.
While {{Section 5.2 of I-D.ietf-tiptop-ip-architecture}} provides some guidance on routing in deep space networks, the WG only considers environments with long delays and/or intermittent connectivity. Its charter excludes IP networking on LEO, MEO and GEO constellations, which this document addresses.

{{RFC9717}} proposes a routing architecture for satellite constellations based on IS-IS and Segment Routing, dividing the constellation into areas for scaling purposes.
It shares the direction of this document by relying on existing IETF protocols, and its combination of a distributed IGP with path computation aligns with {{hybrid-control}}.
It differs in how users attach to the constellation: User Terminals are assumed to associate directly with satellites and obtain addresses from a local ground station.
Reachability towards UT and ground stations then relies on label stacks imposed at the edge.
This document makes no such assumptions, as User Terminal attach to the Access Network whose technology defines how it is addressed.
For instance, in 5G NTN, UT traffic is tunnelled to the Ground Network and is not visible to the Space Network.

# Open Questions

The principles of this document leave several questions open which the SPACE RG should investigate.
The working hypothesis of this document is that existing IETF protocols, possibly with existing or ongoing extensions, can answer them.
Evaluating this hypothesis requires experiments on representative constellations that the SPACE RG should provide, which could be formulated using {{I-D.piraux-space-constellation-code}}.
The following questions can serve as a basis to conduct such investigations.

Topology changes:
: How do distributed protocols behave when links fail to establish or close earlier than predicted, and how can transient loops be avoided during both planned and unplanned changes?

Routing at scale:
: At which scale do link-state protocols require hierarchy in the Space Network, and how does the reduced topology view of a hierarchical design affect the quality of the paths selected?

Predicted information:
: How much can predicted link availability improve convergence or path selection over a reactive baseline, and how does this benefit depend on the accuracy of the predictions?

Ground Network attachment:
: How should the Ground Network attach to the Space Network, for instance as part of a common routing domain or by exchanging routes across an administrative boundary?

Egress selection:
: How can the Space Network select the Feeder Links through which traffic leaves it, given their capacity and other possible constraints on where traffic is delivered to the ground?

Answers to these questions may lead to further documents, for instance on the applicability of specific protocols to constellation networks.

# Security Considerations

Each of the IETF protocols referenced in this document comes with security considerations that remain relevant in the context of constellation networks.
Known countermeasures are still expected to be applicable in this case.

Security considerations specific to satellite constellations, for instance related to the lifecycle of physically inaccessible nodes, apply regardless of the network architecture adopted and are left for a separate document.

# IANA Considerations {#iana}

This document has no IANA actions.


--- back

# Acknowledgments
{:numbered="false"}

We thank Thomas Wirtgen, Louis Navarre and Pierre Vanliefland for their comments on the first version of this document.
