Some users have had problems with the default settings for communication from DCS-BIOS to DCSFP.

Default UDP socket opened by DCS-BIOS is:
`239.255.50.10` using port `5010`

If you are having problems, try changing the port and or IP address for the UDP socket.
The setting for DCS-BIOS resides in `ProtocolIO.lua`.

`function BIOS.protocol_io.DefaultMulticastSender:send(msg)
	socket.try(self.conn:sendto(msg, "239.255.50.10", 5010))
end`


Remember that you need to restart the mission in DCS and you have to change the setting in DCSFP too.