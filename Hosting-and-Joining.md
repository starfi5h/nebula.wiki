# Joining 
Players wishing to join a game may do so in multiple ways:

### Join by IP

Go to Multiplayer -> Join Game, then enter the IP address of Host. If the port is not specified, it would use default port 8469.  
![join1](https://user-images.githubusercontent.com/50672801/167404644-d2e519f7-c1b8-42d0-a186-3c2485ffbf89.jpg)


### Join by Discord rich presence

You can accept an invitation from Host, or send Host a request to join the game. See [discord rich presence](https://discord.com/rich-presence) for more info. 


![send invite to clients](https://user-images.githubusercontent.com/50672801/167411418-8b1ddf8b-2be6-4048-a0f4-a0843085cdb0.jpg)
![send join request to host](https://user-images.githubusercontent.com/50672801/167413949-c0544d56-d80e-478a-a0cc-9d486c4b29c0.jpg)


# Hosting 

The default port is 8469, it is configurable in settings. Nebula uses WebSocket to transfer packets, so the host needs to have a publicly accessible IP address for TCP:  

- Local IP  - If both Host and clients are in the same LAN.
- IPv6 IP - If both Host and clients have IPv6 addresses.
- IPv4 IP - If Host is not behind NAT.  

Make sure to let `DSPGame.exe` pass through the firewall.  
You can type `/info` in the in-game chat (open with `Alt + ~` by default) to see the status of the port.  
If the host is behind NAT, it would need to do NAT traversal. Below are some methods to do it:  


## Port forwarding  
If the router doing NAT is accessible, you can do port-forwarding.  Once you forward the port, you can use `/info` (or online port check tool) to check the port status, it should show `Port status: Open`.  

## Reverse proxy
### Ngrok
The mod has build-in Ngrok support. By enabling the option and typing in Ngrok token, the game will download Ngrok to the mod folder when hosting for the first time. After installation is completed, type `/info` in chat then copy Ngrok address. The clients can now join by inputting the Ngrok address.  
For free account Ngrok address will be reset each time, and has limited bandwidth and usage too.  

### FRP
[Fast Reverse Proxy](https://github.com/fatedier/frp).

## VPN
You can also use VPN services such as Zerotier, Radmin or Hamachi.  
  
### ZeroTier
[How to Create a VPN tunnel with ZeroTier (Windows)](https://support.paperspace.com/hc/en-us/articles/115004997928-How-to-Create-a-VPN-tunnel-with-ZeroTier-Windows-) is a tutorial on paperspace. For the latest version the difference is that in step 5 and 6 you'll need to open the control panel and enter Network ID there.


# Reference

[戴森球计划FRP联机教程](https://www.bilibili.com/video/BV1gF41147Q6) - 14 minutes video for FRP  
[來試試 ZeroTier One 吧！ | Minecraft 開服教學](https://youtu.be/GGoKI3rDACk) - 3 minutes video for ZeroTierOne  