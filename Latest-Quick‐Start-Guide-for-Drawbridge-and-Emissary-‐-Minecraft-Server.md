## How does Drawbridge + Emissary work?
Drawbridge reverse proxy and the Emissary client are designed to simplify serving self-hosted applications, securely, across networks. 

In practice, Drawbridge sits in front of your self-hosted networked application, and _only_ allows authorized Emissary clients to access your self-hosted services.

## Protecting a Minecraft Server with Drawbridge
For this tutorial, we will have a Minecraft server be our self-hosted server we want to protect. 

### Download and Run Drawbridge
[I download and run the latest version of Drawbridge](https://github.com/dhens/Drawbridge/releases). 

When I run Drawbridge, it opens my default browser (on macOS and Windows) to access the Drawbridge Dashboard.
**Note that by default the Drawbridge admin panel is only accessible from the machine it is installed on via the localhost listening address.**

### Drawbridge Onboarding
Since this is my first time using the Drawbridge Dashboard, a setup prompt will appear, asking for the server IP Drawbridge should be accessible from. I will enter my (not real) WAN address. You can find this address by visiting a site like https://ipchicken.com.
![image](https://github.com/dhens/Drawbridge/assets/11623868/ae2ead59-f0b1-4171-ae83-f707781f500a)

### Creating a Protected Service in Drawbridge
Under the _Protect new Service_ section, I'll _Name_ my service "My Minecraft Server", enter 127.0.0.1 for the IP (since it is running on the same machine as Drawbridge), and enter 25565 for the port. If you are running your Minecraft server on a different machine, you should enter that IP here.

I click _Submit_, and we now can see our service in the Protected Services section of the dashboard!
![image](https://github.com/dhens/Drawbridge/assets/11623868/939b8c07-b49c-4979-91e0-ea79e4d36fd8)

### Forwarding the Drawbridge Port on your Router
Now, go into your router settings page and forward the port 3100, and make sure to set the protocol to TCP. This is so Emissary can talk to Drawbridge later. 

Drawbridge should now be successfully configured! Now Drawbridge knows where to send traffic when an Emissary client connects to it! 

Next, we will connect to our Minecraft server using Emissary.

## Connecting to Drawbridge from the Emissary client
Now, I want to have my friend Matthew join my Minecraft server. He can't connect to the Minecraft server directly, since we have configured it to go through Drawbridge. 

### Download and Run Emissary
Matthew [downloads the latest version of Emissary](https://github.com/dhens/Emissary-Daemon/releases) and runs it on his machine. On its first run, it says that the Drawbridge admin needs to send him a key and some certificate files as pictured below:

If you remember the [Drawbridge Continued: Generate mTLS Keys](#drawbridge-continued-generate-mtls-keys) step we did earlier, we will send those mTLS files to Matthew now.

Matthew takes the `ca.crt`, `emissary-mtls-tcp.crt`, and `emissary-mtls-tcp.key` files and places them in the "put_certificates_and_key_from_drawbridge_here" folder that Emissary created.

Now, when he launches Emissary he is greeted with a prompt to connect to the Drawbridge server! This is the IP or hostname we used earlier when we first visited the Drawbridge page. This IP or hostname is also shown in the header of the Drawbridge Dashboard, in case you forgot.

Once Matthew enters the Drawbridge IP, our router's public ip from earlier (50.146.228.20) and port and connects, he can see our Minecraft Protected Service is available on his machine now at localhost:3200!
![emissary_server_services](https://github.com/dhens/Drawbridge/assets/11623868/0eab6e63-f760-49fd-b244-f94d8ad249b2)

Now, Matthew launches Minecraft and enters the address for the Minecraft Server address and port as it was listed in Emissary:
<img width="857" alt="image" src="https://github.com/dhens/Drawbridge/assets/11623868/aa45fcb2-a25d-4238-b5ec-114d3be9176a">

Congratulations! If you made it this far, you hopefully are able to access your Drawbridge Protected Service from an authorized Emissary client!

