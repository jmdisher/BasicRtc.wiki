Download the latest [release](https://github.com/jmdisher/BasicRtc/releases) and unzip it.

From there, you can run `java -Xmx8m -jar BasicRtc/BasicRtc-v0.1.jar --verbose 9000 BasicRtc/www` to start it on port 9000 (listens on all interfaces).  Note that you can omit the `--verbose` if you don't want to see rooms being created/destroyed or the messages passed between clients.

This can be tested at `http://127.0.0.1:9000/chat/index.html`.

## URL search string parameters to the client

* Adding `debug` will enable a large textarea at the bottom of the page which will show all the signalling messages being sent and received by the client
* The default room name is called `default` but this can be changed by adding `room=other_room` as a parameter.  This allows multiple concurrent pairs of users to be waiting to connect as they are paired by this room name

So, combined, this would lead to something like `http://127.0.0.1:9000/chat/index.html?debug&room=testing`