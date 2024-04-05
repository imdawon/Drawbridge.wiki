Drawbridge is a cross between a reverse proxy and a bastion host. It sits in front of self-hosted applications, and forwards requests from the Emissary client to those applications. This allows us to expose our applications to the internet with a "drawbridge" keeping uninvited guests out. 

Drawbridge is not designed to sit in front of applications that should be accessible to anyone e.g an e-commerce site. Drawbridge is best used to protect important services that only authorized users can access, like an SSH server or an admin dashboard.

Even if your self-hosted server is vulnerable, Drawbridge will ensure only authorized Emissary clients can access that self-hosted server. If you ran an ssh server affected by the recent xz backdoor, but only allowed access to it via Drawbridge, your server would not be vulnerable.

## Drawbridge
### Command-line Arguments
There are command-line arguments you can pass to modify Drawbridge's behavior:
- fapi: the listening host and port for the drawbridge dashboard page e.g localhost:3000
- sqlfile: file name for Drawbridge sqlite databas
- env: the environment that Drawbridge is running in (production, development). "development" increases logging verbosity.

### Drawbridge Dashboard
The main way to interact with Drawbridge is via the Dashboard. If you're on macOS or Windows, it will open automatically in your default browser. It is also accessible via http://localhost:3000.

You will use the dashboard to create Protected Services and manage authorized Emissary Clients.
![image](https://github.com/dhens/Drawbridge/assets/11623868/a1b70d6a-10d4-4d14-be2f-119c59886885)

#### Main Page - Onboarding Popup
On your first time launching, a popup will appear with a form to configure Drawbridge. This step is _critical_ as the info you enter for the listening address is what is used for the Certificate Authority used to create mTLS keys and certificates for Emissary clients. 

![image](https://github.com/dhens/Drawbridge/assets/11623868/3f52b943-9ed8-4739-ac71-b97de5ecc961)


##### What IP should Drawbridge be accessible from?
If you enter an IP different than what the Emissary clients will be connecting to, the certificate verification will fail and Emissary clients will reject the handshake presented by Drawbridge. 

The IP address entered during this step is usually a WAN address e.g 102.42.100.53. If you enter a WAN address, Drawbridge will listen on all interfaces on _0.0.0.0_. It is possible to enter a LAN address if you only want Drawbridge to be accessible from your LAN. In this case, Drawbridge will only listen on the LAN IP entered in the form.

##### Optional private daily ping
Optionally, you can choose to have Drawbridge upload a daily ping for me to estimate the amount of daily active Drawbridge users. It has been designed to not allow me to associate a ping with a particular user. There is a [more in-depth post on X explaining how we privately and anonymously collect this metric.](https://x.com/dawsohen/status/1774084320514474072)

##### Closing remarks - Onboarding Popup 
Once submitted, you can always go back and modify your analytics settings.
Currently, you cannot change your listening IP without breaking things for any existing Emissary clients. Changing the IP generates a new Certificate Authority, and it will have a new IP value that the Emissary clients won't recognize. This will be fixed in the future to amend all Emissary clients with a new valid certificate.


#### Protected Services
A Protected Service is a self-hosted application you'd like to make available to authorized Emissary clients. Once you create one, an Emissary client that connects to your Drawbridge server can choose to access it locally on their machine.
![image](https://github.com/dhens/Drawbridge/assets/11623868/03577507-e941-46de-b968-32d093e1bd78)

#### Emissary Clients Page
The Emissary Clients page is where you can create and manage authorized Emissary clients. The Emissary client itself should be shared with users / for deployment exclusively via the Emissary Bundles feature.

![image](https://github.com/dhens/Drawbridge/assets/11623868/d614dd9d-98b0-466d-98a0-47bb346d018e)


##### Emissary Bundles
An Emissary bundle contains the Emissary application, as well as the certificate, keys, and Drawbridge server IP. An Emissary bundle should be created for each device you want to allow access to your Drawbridge server and Protected Services.

To generate the bundle, Drawbridge executes the following steps:
1. Accesses the GitHub Release API to find the latest Emissary release version
2. Verifies the URL returned by the GitHub API starts with "https://api.github.com/repos/dhens/Emissary-Daemon/releases/" to prevent MitM attacks intercepting our request to GitHub and giving us a malicious URL
3. Downloads the zipped Emissary client and signature file for the requested platform
4. Verifies the zipped Emissary file has been signed by the Drawbridge & Emissary Signing Key, which is hardcoded in the Drawbridge binary
5. Generate the Emissary certificate and mTLS pub/priv key
6. Save the Drawbridge listening address and port to a txt file
7. Zip the Emissary client and files from steps 5 and 6 and save in the Drawbridge directory
8. Return zipped file to Drawbridge admin to download

##### Manage Emissary Device Fleet
Once an Emissary Bundle is created, an entry gets added to this section (this may take up to 10 seconds). You can view the connection status, IP, and the last time Emissary made a connection to Drawbridge.

You can also revoke an Emissary client's certificate and deny any new connections from that device. You can just as easily restore access to a device.

## Emissary
[The Emissary client](https://github.com/dhens/Emissary-Daemon) is a lightweight daemon that attempts to automatically connect to the Drawbridge server as listed in the bundle/drawbridge.txt file.

Once connected, Emissary will ask Drawbridge to list the available protected services. 

For each Protected Service returned, Emissary will create a tunnel to that service through Drawbridge, and expose the tunnel on the localhost address and a port based on the Protected Service ID.

This is how Emissary can be run 24/7 without interfering with the rest of your network interfaces, like VPNs. In the future, it will be possible to configure DNS names for the Protected Services tunnels instead of having to connect via localhost:xxxx.