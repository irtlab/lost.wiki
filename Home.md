# LoST<sup>2</sup>

LoST<sup>2</sup> is a protocol for geographic service discovery on the Internet. The protocol allows a client to discover network services related to the client's area of interest specified as a geographic object. LoST<sup>2</sup> is a generalized version of the original LoST protocol ([RFC 5222](https://www.rfc-editor.org/rfc/rfc5222.html)) developed for next-generation emergency calling.

A LoST<sup>2</sup> service consists of the following logical entities:
  * **LoST seeker**: An application using LoST<sup>2</sup> to discover network services
  * **LoST resolver**: A local service that resolves LoST<sup>2</sup> requests on behalf of seekers
  * **LoST server**: A server entity that routes LoST<sup>2</sup> requests received from resolvers and other servers
  * **LoST publisher**: An entity submitting service descriptors to the LoST<sup>2</sup> service
  * **LoST responder**: An entity resolving LoST<sup>2</sup> requests to service descriptors
  