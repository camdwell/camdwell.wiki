# Away from home

> Written for release 0.5.12 (Linux server 0.5.2), which is coming. The current release (0.4.4, Linux server 0.4.3) has some of this missing: full-quality recording, rules and the snapshot library, built-in recognition, and the sound enhancer are in the [0.5.12 beta](https://github.com/camdwell/camdwell/releases) and the iPhone beta.

Remote viewing is off unless you turn it on. There are two ways.

## A private network to your home

A VPN to your home, or a private network such as Tailscale, makes your phone behave as if it were at home. The app then reaches the cameras directly and no server is needed. This is the simplest and the safest way.

## Through the Camdwell server

1. Run the [Linux server](Installing) at home.
2. Give it a web address of your own, for example with your own domain and a Cloudflare tunnel. Use HTTPS.
3. In the iPhone or iPad app: **Settings, Camdwell Server**, then the address and the server's password.

The server's cameras appear on walls named **Remote**, with live video, sound, look-back and turn and zoom, from anywhere the address can be reached.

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

Then `sudo systemctl restart camdwell`. The proxy must add `X-Forwarded-For`. A Cloudflare tunnel does; nginx does with `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`. Name only a proxy you run: the server believes what it says about who is asking.

A browser where you have signed in with the owner's password before is remembered (the Mac and iPhone apps too, from their next builds). It has a sign-in lane of its own, so strangers guessing passwords, even from the same address, can neither lock it out nor slow it down. Changing the password forgets every remembered device.

### Keep it safe

- Choose a long password for the server; it is the only thing between the internet and your cameras.
- Do not forward the server's port from your router without HTTPS in front of it.
- Never post a password or a token in an issue.

## Recorders through the server

The server can take a camera list from the apps and a recorder's login. A view-only camera that names its recorder can then be looked back through from the app, wherever you are. When the recorder is on a network the server cannot reach, but a go2rtc relay that carries its cameras can, the server asks the relay to fetch the footage.
