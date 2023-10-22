I won't go into too much detail here as more thorough explanations exist elsewhere:  https://webrtc.org/

Instead, this is just a very basic primer on how the system works.


## What does WebRTC accomplish?

It is a mechanism for building direct peer-to-peer connections between 2 browsers and a protocol for how different kinds of data can be moved between them, with no intermediary.

The most common kinds of data sent over this channel are probably audio/video streams for video calls.


## How do browsers find each other?

The key point here is that, while the WebRTC connection is made directly between 2 browsers, setting up this connection does require a common intermediary (typically a web server accessed over a WebSocket).  This is to facilitate **signalling**, which is the process by which the browsers establish their connection.


## How do the browsers connect to each other?

You may be wondering how this works, since browsers typically don't allow incoming connections and how would another system even know their IP address or what port they opened.  This is part of what signalling establishes:  It allows each browser to tell the other one the IP addresses it believes it has and what ports it has either directly opened or believes will route to it.  A single such candidate for this connection is called an **ICE candidate**.

Once the browsers have exchanged this list of IP addresses and ports, they begin attempting to connect.  Once one of the candidates works, the connection is up.  If none of them work, the connection fails.


### What about routers/firewalls/NAT?

Typically, allowing a machine from outside your network to directly connect to a machine inside your network requires manually defining a NAT port forwarding rule in the router (saying port X routes to machine Y) or using something like UPnP to dynamically request such an inbound mapping.

WebRTC doesn't rely on either of these, but will attempt to use NAT hole-punching.  To facilitate this, you must configure the WebRTC peer connection with the knowledge of a server which is not in the network of either browser attempting to connect (called a **STUN server**).  This means that those browsers can connect to this STUN server and it will always know their public IP address and the port they used to make the request.

The STUN server returns that IP and port information to the browser which it then uses to tell the other browser how it may be contacted (it becomes an ICE candidate).  The reasoning here is quite clever:  Since data (a UDP datagram, specifically) went _out_ through that port, data can go back _in_ through it.

While this doesn't work in all configurations, it seems to work in most.  Technically speaking, this will NOT work behind a **symmetric NAT**, but most networks use **asymmetric NAT**, which permits this.


### What if they can't agree on any ICE candidate?

If the browsers cannot find any way to connect, a special intermediary server can be used (called a **TURN server**).  As BasicRtc doesn't use TURN servers, this is beyond the scope of this primer.


## How do the browsers describe what they want to do?

While ICE is used to describe how the browsers find and connect to each other, we need a way to describe what data they want to send (codecs, etc) since the browsers need to agree on this data (if one browser only has video codecs A and B, and the other only has C and B, they should choose B and not A or C, even though they may favour those).

This data is sent over signalling as the **SDP** format.  One browser sends an **offer** (what it can do) while the other responds with an **answer** (the subset of the offer it prefers).

With that information, the data can start to flow between the browsers.


# Glossary of terms

* **WebRTC** - "Web Real-Time Communication" is a protocol for peer-to-peer data connections between browsers
* **WebSocket** - A commonly-used way to maintain a persistent connection to an HTTP server in order for the browser and server to send bidirectional data
* **Signalling** - How the peers find and describe each other (using an intermediary)
* **ICE** - "Interactive Connectivity Establishment" is a protocol for describing possible connection candidates between 2 peers 
* **SDP** - "Session Description Protocol" is a standard for describing data formats (formats, codecs, etc)
* **NAT** - "Network Address Translation" is the way that an entire network of machines can appear as one machine to the outside world but still maintain individual network connections and state
* **UPnP** - "Universal Plug and Play" is a network protocol which allows devices on a network to discover each other and establish services
* **UDP** - "User Datagram Protocol" is a network protocol for sending user-defined packets of data between machines
* **STUN** - "Session Traversal Utilities for NAT" is a protocol to discover the public address of a machine which may be behind a NAT
* **TURN** - "Traversal Using Relays around NAT" is a protocol where an intermediary is used for routing data when NAT configuration prevents direct connections between peers
* **Symmetric NAT** - An uncommon way of configuring a NAT router such that ports opened in the NAT to contact IP X can only receive incoming data from IP X and will reject data from different addresses attempting to use this port
* **Asymmetric NAT** - The common, and simpler, way of configuring a NAT router such that a port opened for external communication will allow data to flow back into it from any address


# Further reading

* The main WebRTC site:  https://webrtc.org/
* A good top-level primer from Mozilla:  https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Protocols