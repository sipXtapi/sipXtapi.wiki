# sipXmediaLib Overview

## Contents
* [1 Overview](SipXmediaLib_Overview#Overview)
* [2 Objects/terms](SipXmediaLib_Overview#Objects.2Fterms)
* [3 sipXmedia Architecture](SipXmediaLib_Overview#sipXmedia_Architecture)
* [4 Resource Types](SipXmediaLib_Overview#Resource_Types)
* [5 FAQs](SipXmediaLib_Overview#FAQs)
     * [5.1 How do I enable wideband and HD audio quality so that I can take advantage of wideband and HD audio devices or codecs?](SipXmediaLib_Overview#How_do_I_enable_wideband_and_HD_audio_quality_so_that_I_can_take_advantage_of_wideband_and_HD_audio_devices_or_codecs.3F)
    * [5.2 Why is there both a MpCallFlowgraph and a MpTopologyFlowgraph?](SipXmediaLib_Overview#Why_is_there_both_a_MpCallFlowgraph_and_a_MpTopologyFlowgraph.3F)
    * [5.3 Should I use the MpCallFlowgraph or the MpTopologyFlowgraph?](SipXmediaLib_Overview#Should_I_use_the_MpCallFlowgraph_or_the_MpTopologyFlowgraph.3F)
    * [5.4 How do I set which flowgraph type gets used?](SipXmediaLib_Overview#How_do_I_set_which_flowgraph_type_gets_used.3F)


## Overview
The sipXmediaLib is a robust full featured VoIP audio media processing engine that (Video is in the works, email us to help). sipXmediaLib supports narrow band, wideband and HD audio. It supports RTP streaming [[RFC 1889](http://tools.ietf.org/html/rfc1889)], [[RFC 1890](http://tools.ietf.org/html/rfc1890)], [[RFC 3550](http://tools.ietf.org/html/rfc3550)] and [[RFC 3551](http://tools.ietf.org/html/rfc3551)] over UDP, TCP, multicast and can easily support other RTP transports abstracted by the [sipXportLib](SipXportLib_Overview) socket interface. STUN and TURN are also supported using the sipXportLib socket abstraction. The media processing engine is exposed through an abstract API defined in the [sipXmediaAdapterLib](SipXmediaAdapterLib_Overview). sipXmediaLib can be used independently of the [sipX SIP stack](SipXtackLib_Overview) (e.g. sipXmediaLib is used with reSIProcate in [reCon](http://www.resiprocate.org/Recon_Overview) and commercial applications.). sipXmedia can also be used with the sipX SIP stack via the sipXtapi API providing a complete SIP and media engine for server and client VoIP applications. The sipXmediaLib provides a whole suite of capabilities for client and server based VoIP applications:

* RTP and RTCP Stacks
* Narrow and Wideband audio processing support
* Configurable Frame Size Processing (e.g. 10 and 20 milli-seconds frames)
* RTP Codecs:
     * DTMF:
        * [RFC 2833](http://tools.ietf.org/html/rfc2833)/[RFC 4733](http://tools.ietf.org/html/rfc4733) DTMF tones
    * Ultra-Wideband Codecs (>8KHz or >16K samples/sec):
        * Opus ([RFC 6716](http://tools.ietf.org/html/rfc6716))
        * [Speex](http://speex.org/) UWB
        * Linear 16 PCM (22.05K, 24K, 32K, 44.1K and 48K samples/sec)
    * Wideband Codecs (3k-8KHz, 8K-16K samples/sec):
        * Opus ([RFC 6716](http://tools.ietf.org/html/rfc6716))
        * [Speex](http://speex.org/) WB
        * G.722
        * G.722.2 ([AMR-WB](http://en.wikipedia.org/wiki/AMR-WB))
        * AAC
        * Linear 16 PCM (11.025K and 16K samples/sec)
    * Narrowband Codecs (300-4KHz or <=8K samples/sec):
        * iLBC - [RFC 3951](http://tools.ietf.org/html/rfc3951)
        * [Speex](http://speex.org/) NB
        * [AMR](http://en.wikipedia.org/wiki/Adaptive_Multi-Rate)
        * [GSM-FR 06.10](http://en.wikipedia.org/wiki/Full_Rate)
        * G.711
        * G.726
        * G.729
        * Linear 16 PCM (8K samples/sec)
* STUN and TURN support for NAT/firewall traversal
* Flexible Conference Bridge
    * Run-time configurable mixing
    * Arbitrary participant-to-participant mixing weights
    * Fixed-point or floating-point mixing weights
    * Whisper Functionality
    * Side-bar Conversations
* DTMF Tone Generator
* Record Resources (to buffer and to file)
* Playback from file or buffer
* Mixer Resources
* Acoustic Echo Cancellation
* Dejitter/Jitter Buffer
* Pluggable Codecs
* Configurable and Dynamically Editable Resource Topology
* Many commercially available plugins (e.g. AGC, VAD, Adaptive Dejitter, PLC, Speaker Selection)

## Objects/terms
* resource ([MpResource](http://sipx-build.sipez.com:8082/sipX/sipXmediaLib/doc/sipxmedialib/class_mp_resource.html)) - a component with one or more inputs and/or outputs that provides a source, sink or filter type processing on media frames. Think of a component stereo system with inputs and output connected via patch cords between the components.
* frame ([MpBuf](http://sipx-build.sipez.com:8082/sipX/sipXmediaLib/doc/sipxmedialib/struct_mp_buf.html), [MpAudioBuf](http://sipx-build.sipez.com:8082/sipX/sipXmediaLib/doc/sipxmedialib/struct_mp_audio_buf.html), [MpVideoBuf](http://sipx-build.sipez.com:8082/sipX/sipXmediaLib/doc/sipxmedialib/struct_mp_video_buf.html)) - a single chunk of audio or video media that gets pass through resources in a flowgraph. Audio frame usually contains 10 or 20 milliseconds of 16-bit linear audio at 8K, 16K, 32K or 48K samples per second.
* flowgraph ([MpFlowGraphBase](http://sipx-build.sipez.com:8082/sipX/sipXmediaLib/doc/sipxmedialib/class_mp_flow_graph_base.html), [MpTopologyGraph](http://sipx-build.sipez.com:8082/sipX/sipXmediaLib/doc/sipxmedialib/class_mp_topology_graph.html), [MpCallFlowgraph (depricated)](http://sipx-build.sipez.com:8082/sipX/sipXmediaLib/doc/sipxmedialib/class_mp_call_flow_graph.html)) - set of media device inputs and outputs and resources chained together for audio processing for a single call or conference.
* resource topology ([MpResourceTopology](http://sipx-build.sipez.com:8082/sipX/sipXmediaLib/doc/sipxmedialib/class_mp_resource_topology.html))) - the order and arrangement in which the resources and their inputs and outputs of a given flowgraph are connected.
* resource factory ([MpResourceFactory](http://sipx-build.sipez.com:8082/sipX/sipXmediaLib/doc/sipxmedialib/class_mp_resource_factory.html)) - factory for abstractly constructing named resource types.






