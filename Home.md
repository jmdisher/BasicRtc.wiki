BasicRtc is a very minimal WebRTC client and signalling server.

It is designed to be used for individual 1-on-1 video/audio calls with a chatroom.

The server doesn't handle SSL, relying on a proxy for SSL termination as that seems to be more common these days and allows easier certificate management.


## Corners cut to simplify the implementation and lighten server load

* The call will only start once **precisely 2 users** have joined
* A **camera is required** to even attempt to join the call
* The server will timeout if the first user has been waiting in the chatroom for 30 minutes
* WebRTC renegotiation is NOT supported (as the signalling connection to the server is dropped once the call starts)
* No TURN server is provided
* Currently relies on the public STUN server:  `stun.l.google.com:19302`


## Positives regarding these decisions

* This can easily be stitched into an existing website by adding a proxy rule
* The server is incredibly low-cost to run (`-Xmx8m`)
* Provides a ready-to-use minimal video call system
