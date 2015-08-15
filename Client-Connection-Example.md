To create an OpenVPN Client connection you must must setup the configuration and then start the client. The files must be full file paths if they do not reside in the executing folder. 

For OSX, you must have a TAP or TUN device setup either through third party software such as Tunnelblick, or through OSX modules. Try "tun" to see if the device exists. The program may also be required to run with elevated privileges to access the device.

Example:

config := openvpn.NewConfig()
config.Device("dev")
config.Remote("127.0.0.1", 1194)
config.SetClientFiles("ca.crt", "client.crt", "client.key", "dh1024.pem")
vpn := openvpn.NewProcess()
vpn.SetConfig(config)
vpn.Start()