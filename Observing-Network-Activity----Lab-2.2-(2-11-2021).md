In this lab we were able to not only install Wireshark but we were able to access Wireshark and use it to find MAC addresses, ICMP pings, ARP pings. Also we were able to find both the source and destination IP addresses and non-IP addresses using Wireshark. While using the program we saw how it was able to continuously ping addresses to find ARP pings and when we ran a command we were able to see the fruits of our labor and see our command as ICMP pings. Then if we wanted to at the top filter bar we could filter out all the random pings so we could see our 6 ICMP pings.

## Commands Used

sudo apt install Wireshark -y
ping (address)
ping -c1 (address) Allowed for a certain number of pings
ping -c3 (address) Allowed for a certain number of pings
arp -a