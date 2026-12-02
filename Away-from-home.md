# Away from home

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

### Keep it safe

- Choose a long password for the server; it is the only thing between the internet and your cameras.
- Do not forward the server's port from your router without HTTPS in front of it.
- Never post a password or a token in an issue.

## Recorders through the server

The server can take a camera list from the apps and a recorder's login. A view-only camera that names its recorder can then be looked back through from the app, wherever you are. When the recorder is on a network the server cannot reach, but a go2rtc relay that carries its cameras can, the server asks the relay to fetch the footage.
