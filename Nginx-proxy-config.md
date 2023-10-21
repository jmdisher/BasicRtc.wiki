If you have an existing Nginx reverse proxy running, you can add this with a stanza like the following (inside the `server` stanza for your SSL port):

    # We install BasicRtc in /chat/
    location /chat/ {
        proxy_pass http://127.0.0.1:9000/chat/;
        proxy_http_version 1.1;
        include proxy_params;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        # Note that we will set a 1-hour read timeout (the app uses 30 minutes, but we just need this to be at least that big and gives room for later changes)
        proxy_read_timeout 1h;
    }

Since the WebSocket listens on `/chat/ROOM_NAME`, this path is important, at least internally (can be aliased if you want the external path elsewhere).