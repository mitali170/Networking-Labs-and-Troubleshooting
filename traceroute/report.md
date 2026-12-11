TRACEROUTE ANALYSIS:

 1. Objective
To investigate the network path taken by packets from a Windows machine to Cloudflare DNS (`1.1.1.1`) using the `tracert` command.
1.1.1.1 is Cloudflare's public DNS resolver IPv4 address.

 2. Environment
- Operating System: Windows
- Tool: Command Prompt (CMD)
- Command: `tracert`
- Destination: `one.one.one.one` (`1.1.1.1`)

 3. Methodology
Executed the following command:
in command prompt:

*tracert one.one.one.one*
<img width="775" height="357" alt="image" src="https://github.com/user-attachments/assets/f6e14cfa-991c-4cae-b3ae-e14008f8ada5" />

The command identifies intermediate network hops between the source machine and the destination.

 4. Observations
- The destination 1.1.1.1 was successfully reached in 8 hops.
- The first hop was the default gateway (192.168.1.1).
- Hop 6 had one non-responsive probe (*).
- Response times varied significantly across hops.
- The final destination responded, and the trace completed successfully.

5. Analysis
- Each hop represents a responding router along the network path.
- The first hop confirms that traffic passed through the local gateway.
- The timeout at hop 6 does not necessarily indicate packet loss because later hops responded.
- Some probes showed unusually high RTT values, but isolated spikes do not prove network congestion.
- Successful communication with 1.1.1.1 confirms end-to-end reachability during this test.

 6. Conclusion
The traceroute investigation successfully identified the responding hops along the route to Cloudflare DNS. The intermediate timeout did not prevent the destination from being reached.

 7. Skills Demonstrated
- Network path analysis
- Basic connectivity troubleshooting
- Technical documentation
