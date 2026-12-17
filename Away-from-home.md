# Away from home

Remote viewing is off unless you turn it on. There are two ways.

## A private network to your home

If your phone already has a private connection to your home network, set up outside Camdwell (for example a VPN on your router, or Tailscale), it behaves as if it were at home. Camdwell has no VPN of its own; it simply uses that connection to reach the cameras directly, and no server is needed. This is the simplest and the safest way.

## Through the Camdwell server

1. Run the Linux server at home: see [[Installing]].
2. Give it a web address of your own, for example with your own domain and a Cloudflare tunnel. Use HTTPS.
3. In the iPhone or iPad app, or the Mac app: **Settings**, **Camdwell Server**. Type the address you open the server's page at, and the password you sign in to that page with. This is called pairing the app with the server.

The server's cameras appear on walls named **Remote**, with live video, sound, looking back and turn and zoom, from anywhere the address can be reached.

The password is kept in the device's Keychain. A wrong password is not tried again by itself: the server shuts out sign-ins for five minutes after five wrong ones.

A paired server does more than remote viewing. The app can look back through what the server recorded, and from version 1.0.21, when the direct connection to a recorder fails and the server also keeps that camera, playback carries on through the server. The Mac app does the same from version 0.5.19.

### Cloudflare Access

If Cloudflare Access stands in front of the address, make a service token for the app and paste it on the same screen.

### Tell the server about the tunnel

Through a tunnel or a proxy, every visitor seems to come from the proxy's address, so five wrong passwords from anyone would make everyone wait. Tell the server the proxy's address, and each visitor is counted alone:

```sh
sudo systemctl edit camdwell
```

Add (with your proxy's address; `127.0.0.1` if it runs on the same machine):

```ini
[Service]
Environment=CAMDWELL_TRUSTED_PROXIES=192.168.1.20
```

Then `sudo systemctl restart camdwell`. The proxy must set `X-Forwarded-For` itself, replacing whatever the visitor sent. A Cloudflare tunnel does; nginx does with `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`. Name only a proxy you run: the server believes what it says about who is asking.

### Accept HTTPS only

The server does not provide HTTPS itself; the tunnel or proxy in front of it does. Once that works, add one more line to the same file:

```ini
Environment=CAMDWELL_REQUIRE_HTTPS=1
```

and restart the service. The server then refuses every request that does not come from the proxy you named, with `X-Forwarded-Proto: https` set by that proxy. Opening `http://<that machine>:8719` directly, even at home, stops working while this is on: use the web address instead.

### Remembered devices

A browser where you have signed in with the owner's password before is remembered (the Mac app from 0.5.13 and the iPhone and iPad app from 1.0.15 do this too). It has a sign-in lane of its own, so strangers guessing passwords, even from the same address, can neither lock it out nor slow it down. Changing the password forgets every remembered device.

### Keep it safe

- Choose a long password for the server; it is the only thing between the internet and your cameras.
- Do not forward the server's port from your router without HTTPS in front of it.
- Never post a password or a token in an issue.

## Recorders through the server

The server can take a camera list from the apps and a recorder's login. A view-only camera that names its recorder can then be looked back through from the app, wherever you are. When the recorder is on a network the server cannot reach, but a go2rtc relay that carries its cameras can, the server asks the relay to fetch the footage.
