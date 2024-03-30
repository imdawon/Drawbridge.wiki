## How does Drawbridge + Emissary work?
Drawbridge reverse proxy and the Emissary client are designed to simplify serving self-hosted applications, securely, across networks. 

In practice, Drawbridge sits in front of your self-hosted networked application, and _only_ allows authorized Emissary clients to access your self-hosted services.

## Protecting a Minecraft Server with Drawbridge
For this tutorial, we will have a Minecraft server be our self-hosted server we want to protect. 

### Download and Run Drawbridge
[I download and run the latest version of Drawbridge](https://github.com/dhens/Drawbridge/releases). 

### Drawbridge Onboarding
When I run Drawbridge, it opens my default browser (on macOS and Windows) to access the Drawbridge Dashboard.
**Note that by default the Drawbridge admin panel is only accessible from the machine it is installed on via the localhost listening address.**

Since this is my first time using the Drawbridge Dashboard, a setup prompt will appear, asking for the server IP Drawbridge should be accessible from. I will enter my (not real) WAN address. You can find this address by visiting a site like https://ipchicken.com.
![image](https://github.com/dhens/Drawbridge/assets/11623868/ae2ead59-f0b1-4171-ae83-f707781f500a)

### Creating a Protected Service in Drawbridge
Under the _Protect new Service_ section, I'll _Name_ my service "My Minecraft Server", enter 127.0.0.1 for the IP (since it is running on the same machine as Drawbridge), and enter 25565 for the port. If you are running your Minecraft server on a different machine, you should enter that IP here.

I click _Submit_, and we now can see our service in the Protected Services section of the dashboard!
![image](https://github.com/dhens/Drawbridge/assets/11623868/939b8c07-b49c-4979-91e0-ea79e4d36fd8)

### Forwarding the Drawbridge Port on your Router
Now, go into your router admin page and forward the Drawbridge port 3100, and make sure to set the protocol to TCP/UDP. This is so Emissary can talk to Drawbridge from outside your LAN. 

Drawbridge should now be successfully configured! Now Drawbridge knows where to send traffic when an Emissary client connects to it! 

### Generating an Emissary Bundle
Before we move on, we need to generate an Emissary Bundle. This contains the Emissary client, which allows other machines to connect to Drawbridge and our Protected Minecraft Service. It also contains a unique mTLS key and certificate used by Emissary.

To generate the Emissary Bundle, click on the "Emissary Clients" tab on the menu bar on the left side of the dashboard. Under the Emissary Bundle section, select the desired OS platform, and click Submit. Drawbridge will then give you a "bundle.zip". We will send this to our friend Matthew so he can connect to our Minecraft Server.
![image](https://github.com/dhens/Drawbridge/assets/11623868/63704946-bec8-4f9a-95da-43b5c94fd126)


## Connecting to Drawbridge from the Emissary client
Remember, Matthew can't connect to the Minecraft server directly with our WAN IP, since we have exposed the Minecraft Server only to Drawbridge. 

### Download and Run Emissary
Matthew unzips the Emissary Bundle we sent to him earlier, and launches Emissary.

Once Emissary connects to Drawbridge, Matthew can see our Minecraft Protected Service is available on his machine now at localhost:3200!
![image](https://github.com/dhens/Drawbridge/assets/11623868/85913190-2124-420f-b0c1-160997c8c658)

Now, Matthew launches Minecraft and enters localhost:3200 as shown in Emissary in the previous step:
<img width="857" alt="image" src="https://github.com/dhens/Drawbridge/assets/11623868/aa45fcb2-a25d-4238-b5ec-114d3be9176a">

Congratulations! If you made it this far, you hopefully are able to access your Drawbridge Protected Service from an authorized Emissary client!

