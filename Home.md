# sipX Wiki

We had a few setbacks due a server failure.  No data was lost, but we are working hard to get things up and running again.
* The subversion server has been fully migrated to this git repo
* Our Jenkins CI machine has been upgraded and migrated to build off of this git repo and the unit test are running again as part of the CI for a few of the autotools platforms
* We are working on getting a Windows node working with the Jenkins CI machine
* Our wiki content has finally been recovered from our busted media wiki server

## About sipXtapi
sipXtapi is a comprehensive set of libraries and [software development kit](SipXtapi_SDK) (SDK) for SIP-based user agents (for end point and server applications). It includes SIP signaling support as well as a robust media framework ([ sipXmediaLib](SipXmediaLib_Overview)). A complete and very feature rich softphone can be built easily by adding a graphical user interface on top of sipXtapi. sipXtapi and its underlying libraries were engineered to be embedded into existing applications to add real-time communications. A vast set of operating systems are supported and new ones are easily added due to the sipXportLib abstractions. sipXtapi is appropriate for low end embedded systems, standard PCs and large scale server solutions requiring media processing.

The original technology was donated to open source by Pingtel Corp. in March of 2004 when Pingtel decided to adopt an open source business model. The sipXtapi technology is considered well tested and very interoperable with other SIP devices. [SIPez LLC](http://sipez.com/) has been maintaining sipX since 2005 and provides commercial support and services. In the last year many new features have been added, especially in the media processing side:

* Wideband and HD Voice Support
* A large set of supported codecs and easy plugin codecs
* Conference bridge with advanced bridging and mixing functions for endpoints and servers
* RTP Transport over Multicast, UDP and TCP
* STUN and TURN support
* Support of multiple input and output devices (e.g. mics and speakers)
* [SDES-SRTP and DTLS-SRTP](srtp) support
* [ICE-Lite (WebRTC Interop)](icelite) support

(see [sipXmediaLib](SipXmediaLib_Overview) for details)

sipX Libraries
* [sipXtapi](SipXtapi_SDK) - high-level telephony API library, hiding complexity of all underlying libraries.
* [sipXcallLib](SipXcallLib_Overview) - manages call signaling and media state, workhorse for sipXtapi.
* [sipXmediaAdapterLib](SipXmediaAdapterLib_Overview) - media processing API, abstraction to allow different media implementations.
* [sipXmediaLib](SipXmediaLib_Overview) - media processing library.
* [sipXtackLib](SipXtackLib_Overview) - HTTP, XML RPC, MIME and SIP signal handling library.
* [sipXsdpLib](SipXsdpLib_Overview) - SDP media codec negotiation and handling library.
* [sipXportLib](SipXportLib_Overview) - sipX OS portability library. Provides the base for all other sipX libraries.

## Example applications
sipXtapi library have following example applications under sipXcallLib/examples folder:

* placeCall/receiveCall - console example and testing applications.

sipXmediaAdapterLib has an example application in its sipXmediaAdapterLib/examples folder:

* mstream - console application for sipXmediaAdapterLib controlling.

## recon
Recon is an exciting marriage of comprehensive sipXmediaLib media processing facilities with well known reSIP SIP handling library. You may find more information on [recon official wiki](https://www.resiprocate.org/Recon_Overview). Don't forget to check out recon's very nice console example/testing utility [testUA](https://www.resiprocate.org/Using_testUA).

## Documentation
* [sipX Libraries Doxygen Documentation](sipX-Libraries-Doxygen-Documentation)
* [sipXtapi (high level API) overview](http://sipez.com:8082/sipX/sipXcallLib/doc/sipXtapi/html/index.html)

## Test Results
* [sipX unit test results](sipX-Unit-Test-Results)
