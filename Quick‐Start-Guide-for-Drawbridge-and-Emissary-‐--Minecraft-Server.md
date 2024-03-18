🎥 View the tutorial video here:
<blockquote class="twitter-tweet" data-media-max-width="560"><p lang="en" dir="ltr">How to use Drawbridge and Emissary to protect your self-hosted applications in 5 minutes or less 🔒<br><br>This was recorded using Drawbridge v0.4.2-alpha and Emissary v0.2.2-alpha. <a href="https://t.co/xK3jLrsWz8">pic.twitter.com/xK3jLrsWz8</a></p>&mdash; Dawson Hensel (@dawsohen) <a href="https://twitter.com/dawsohen/status/1769827133130740205?ref_src=twsrc%5Etfw">March 18, 2024</a></blockquote> <script async src="https://platform.twitter.com/widgets.js" charset="utf-8"></script>

## How does Drawbridge + Emissary work?
Drawbridge reverse proxy and the Emissary client are designed to simplify serving networked applications, securely, across networks. In practice, Drawbridge sits in front of your self-hosted networked application, and _only_ allows authorized Emissary clients to access protected services.

## Protecting a Minecraft Server with Drawbridge
For this tutorial, we will have a Minecraft server be our networked application we want to protect. 

I am running the Minecraft Server on a computer on my network, with an IP of 192.168.1.2 on port 25565. My router's public IP is 50.146.228.20, which we will need to give to people later to connect to Drawbridge.

### Download and Run Drawbridge
[I download the latest version of Drawbridge](https://github.com/dhens/Drawbridge/releases) and install it on the same machine as my Minecraft server. When I run Drawbridge, it tries to open my default browser to access the admin page if I am on a Windows machine. 
**Note that by default the Drawbridge admin panel is only accessible from the machine it is installed on.**

### Drawbridge Onboarding
Since this is my first time using the Drawbridge Dashboard, a prompt will appear, asking for the server IP or domain name that an Emissary client will use to connect from another network. I'm going to set my IP to 0.0.0.0 so Drawbridge can listen on all interfaces. I don't want to set up a hostname and DNS records, but a hostname is also valid here.

<img width="1066" alt="image" src="https://github.com/dhens/Drawbridge/assets/11623868/577bf3df-47e2-48f0-9556-ec87ffee14f9">

### Vocabulary: Protected Services
A Protected Service is a server that you want to allow Drawbridge to expose to Emissary clients via a proxy. Creating a Protected Service in Drawbridge tells Drawbridge where to route an Emissary client's traffic. In this case, we want to expose a Minecraft server to our Emissary clients.

### Creating a Protected Service in Drawbridge
I now need to tell Drawbridge about my Minecraft Server so it can route our Emissary clients to it. Under the _Protect new Service_ section, I'll _Name_ my service "My Minecraft Server", enter 127.0.0.1 for the IP, and enter 25565 for the port. If you are running your Minecraft server on a different machine, you should enter that IP here instead of 127.0.0.1.

I click _Submit_, and we now can see our service in the Protected Services section of the dashboard!
<img width="1066" alt="image" src="https://github.com/dhens/Drawbridge/assets/11623868/24516203-fb73-4f01-bbde-06aa29cadeab">

### Drawbridge Continued: Generate mTLS Keys
Now, we need to generate some files Emissary will need to securely talk to Drawbridge. Click the _Generate button_ next to the _Generate Certificates and Key for an Emissary client_ section. If it works, you should see a message saying _Successfully saved Emissary Certificates and Key to "emissary_certs_and_key_here" to local filesystem_. Keep this in mind as we will need the files saved to this folder later.
![image](https://github.com/dhens/Drawbridge/assets/11623868/010ff640-5aa8-478a-890f-ffee15033d51)


### Forwarding the Drawbridge Port on your Router
Now, go into your router settings page and forward the port 3100, and make sure to set the protocol to TCP. This is so Emissary can talk to Drawbridge later. 

Drawbridge should now be successfully configured! Now Drawbridge knows where to send traffic when an Emissary client connects to it! 

Next, we will connect to our Minecraft server using Emissary.

## Connecting to Drawbridge from the Emissary client
Now, I want to have my friend Matthew join my Minecraft server. He can't connect to the Minecraft server directly, since we have configured it to go through Drawbridge. 

### Download and Run Emissary
Matthew [downloads the latest version of Emissary](https://github.com/dhens/Emissary-Daemon/releases) and runs it on his machine. On its first run, it says that the Drawbridge admin needs to send him a key and some certificate files as pictured below:

![image](https://github.com/dhens/Drawbridge/assets/11623868/3e9050db-548d-43a6-ad5b-6ac3cc20f380)

If you remember the [Drawbridge Continued: Generate mTLS Keys](#drawbridge-continued-generate-mtls-keys) step we did earlier, we will send those mTLS files to Matthew now.

Matthew takes the `ca.crt`, `emissary-mtls-tcp.crt`, and `emissary-mtls-tcp.key` files and places them in the "put_certificates_and_key_from_drawbridge_here" folder that Emissary created.

Now, when he launches Emissary he is greeted with a prompt to connect to the Drawbridge server! This is the IP or hostname we used earlier when we first visited the Drawbridge page. This IP or hostname is also shown in the header of the Drawbridge Dashboard, in case you forgot.

Once Matthew enters the Drawbridge IP, our router's public ip from earlier (50.146.228.20) and port and connects, he can see our Minecraft Protected Service is available on his machine now at localhost:3200!
![emissary_server_services](https://github.com/dhens/Drawbridge/assets/11623868/0eab6e63-f760-49fd-b244-f94d8ad249b2)

Now, Matthew launches Minecraft and enters the address for the Minecraft Server address and port as it was listed in Emissary:
<img width="857" alt="image" src="https://github.com/dhens/Drawbridge/assets/11623868/aa45fcb2-a25d-4238-b5ec-114d3be9176a">

Congratulations! If you made it this far, you hopefully are able to access your Drawbridge Protected Service from an authorized Emissary client!

