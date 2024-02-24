Many internet applications and protocols must dynamically locate the entities providing a particular service. The Domain Name System (DNS)\[[RFC 1035](https://datatracker.ietf.org/doc/html/rfc1035)\] is the most commonly used protocol for this purpose. DNS can map hierarchical service identifiers to service providers using a combination of resource records \[[RFC 2782](https://datatracker.ietf.org/doc/html/rfc2782), [RFC 2915](https://datatracker.ietf.org/doc/html/rfc2915), [RFC 3401](https://datatracker.ietf.org/doc/html/rfc3401)\]. Thus, DNS provides a means to discover service implementations by the service's identity.

Some applications need to dynamically discover services by combining the service's identity and the requestor's location. The location information could be geographic coordinates or a civic address. Consider an emergency calling application where the caller dials 911 and expects to reach a nearby answering service that serves his or her current location.

Location-to-Service Translation Protocol (LoST) \[[RFC 5222](https://www.rfc-editor.org/rfc/rfc5222.html)\] is a HTTP-XML protocol for mapping service identifiers and location in the form of geographic coordinates or a civic address to entities that provide the service for the client's location. The protocol was designed for emergency communications with (fixed and mobile) phones as clients but could be useful in cyber-physical systems, where programs often operate on geographically addressed devices. Unlike DNS-based service discovery, LoST considers the client's location when selecting the appropriate mapping. The protocol was initially designed to determine the most appropriate emergency call answer point based on the caller's location. Incorporating geographic or civic location in the mapping process allows LoST to resolve services that are not necessarily closest to the client with respect to the network topology.

The LoST protocol uses HTTP to transport requests and responses and XML to encode data. Geographic and civic coordinates are encoded in a subset of the Presence Information Data Format Location Object (PIDF-LO) \[[RFC 4119](https://datatracker.ietf.org/doc/html/rfc4119), [RFC 5139](https://datatracker.ietf.org/doc/html/rfc5139), [RFC 5491](https://datatracker.ietf.org/doc/html/rfc5491), [RFC 7459](https://datatracker.ietf.org/doc/html/rfc7459)\]. The PIDF-LO format uses a subset of the Geography Markup Language (GML) \[[GML](https://www.iso.org/standard/75676.html)\] to convey geographic location. The civic address format was initially defined in \[[RFC 4776](https://datatracker.ietf.org/doc/html/rfc4776)\]. The LoST protocol provides three primary functions: find service by location, obtain a service boundary, and list supported services at a server or location. The LoST protocol provides recursive and iterative resolving and support for caching.

The LoST specification only defines the syntax and semantics of requests and responses between a client and a LoST server. It does not specify how to design a scalable service supporting the LoST protocol. Two related RFCs \[[RFC 5582](https://datatracker.ietf.org/doc/html/rfc5582),[RFC 6739](https://datatracker.ietf.org/doc/html/rfc6739)\] propose a global, scalable, resilient, and administratively-distributed service architecture for the LoST protocol. In the architecture, LoST servers are organized in trees according to their coverage regions, where the coverage region of a server higher up in the tree covers the coverage regions of its children. A separate tree for each pair of service type and location profile is created. Designated servers known as forest guides keep track of all existing trees. The client then accesses such service through a resolver that keeps track and maintains trust with the forest guides.

The LoST protocol is extensible. Two extensions have been defined so far. RFC 6197 \[[RFC 6197](https://datatracker.ietf.org/doc/html/rfc6179)\] specifies how a LoST server communicates the service boundary of a listed service to the client. RFC 6451 \[[RFC 6451](https://datatracker.ietf.org/doc/html/rfc6451)\] defines additional mapping parameters to allow a LoST client to obtain $N$ nearest services, services within a distance $X$, or list services that serve a particular location or area. This extension makes the LoST framework applicable in other application domains, e.g., discovering the nearest restaurants or restaurants that serve a particular area.

  * **Data Formats**
    * **GML**
    * **PIDF**: [RFC 3863](https://datatracker.ietf.org/doc/rfc3863): Presence Information Data Format ([requirements](https://datatracker.ietf.org/doc/html/rfc3693))
      * **PIDF-LO**: [RFC 4119](https://datatracker.ietf.org/doc/rfc4119): A Presence-based GEOPRIV Location Object Format
    * [URN for well-known services](https://datatracker.ietf.org/doc/html/rfc5031)
  * Protocols
    * [RFC 5012](https://datatracker.ietf.org/doc/rfc5012): Requirements for Emergency Context Resolution with Internet Technologies
      * [RFC 5222](https://datatracker.ietf.org/doc/rfc5222): LoST: A Location-to-Service Translation Protocol
  * Obtaining Location
    * Geopriv Layer 7 Location Configuration Protocol
      * [Problem Statement and Requirements](https://datatracker.ietf.org/doc/html/rfc5687)
      * [HTTP-Enabled Location Deliver (HELD)](https://datatracker.ietf.org/doc/html/rfc5985)

  * [RFC 5582](https://datatracker.ietf.org/doc/rfc5582): Location-to-URL Mapping Architecture and Framework
  * [RFC 7946](https://datatracker.ietf.org/doc/rfc7946): GeoJSON (RFC 7493)
  * [RFC 5870](https://datatracker.ietf.org/doc/rfc5870): A Uniform Resource Identifier for Geographic Locations ('geo' URI)
  * [RFC 6197](https://datatracker.ietf.org/doc/rfc6197): Location-to-Service Translation (LoST) Service List Boundary Extension
  * [RFC 6451](https://datatracker.ietf.org/doc/rfc6451): Location-to-Service Translation (LoST) Protocol Extensions
  * [RFC 5223](https://datatracker.ietf.org/doc/rfc5223): Discovering Location-to-Service Translation (LoST) Servers Using the Dynamic Host Configuration Protocol (DHCP)
  * [RFC 6739](https://datatracker.ietf.org/doc/rfc6739): Synchronizing Service Boundaries and <mapping> Elements Based on the Location-to-Service Translation (LoST) Protocol
  * https://ng911ioc.org/wp-content/uploads/2020/11/Forest-Guide-RFP-11-20-2020.pdf
  * [RFC 7840](https://datatracker.ietf.org/doc/rfc7840): A Routing Request Extension for the HTTP-Enabled Location Delivery (HELD) Protocol
  * https://www.oregon.gov/oem/Documents/NENA-FIS_for_i3_Solution.pdf
  * https://datatracker.ietf.org/doc/html/rfc5031
  * https://datatracker.ietf.org/doc/html/rfc5012
  * https://datatracker.ietf.org/doc/draft-ietf-ecrit-similar-location/
  * https://www.ietf.org/archive/id/draft-ietf-ecrit-lost-planned-changes-09.txt
  * https://cdn.ymaws.com/www.nena.org/resource/resmgr/standards/NENA-STA-010.3e-2021_i3_Stan.pdf
