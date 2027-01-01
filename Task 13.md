**Task:** 13

**Challenge:** Networking N2: Chatty DNS

**Answer Code:** `d37786d20582127e10933fd70c1851e5354bb2c818b334afcf3c44a457fbe816`

## How I solved it

I opened the given pcap file in Wireshark and started by filtering the DNS traffic. There were many requests, so I used some more filters to find the ones related to `telemetry-sync.example`.

While checking the packets, I noticed some weird looking subdomains which looked like random characters. I checked their DNS query details and collected those labels in Notepad in the same order.

Then I moved to CyberChef to decode them. At first I selected the wrong operation (To Base32 😅), later I changed it to From Base32. I also had some issues with lowercase letters, so I converted the input to uppercase and tried again. Finally I got the readable output.

This task helped me understand how DNS can be misused to send hidden data and how Wireshark can be used to find unusual network requests. I also got to learn a bit about Base32 and CyberChef through practical work.

## What didn't work

Initially I was confused with the filters and also selected the wrong Base32 operation. Some characters were also confusing because letters and numbers looked similar, so I had to verify them again.

## AI Assistance Disclosure

I used AI to understand DNS, Wireshark filters and Base32 decoding, and also to troubleshoot some issues I faced. I did the packet inspection and decoding myself using Wireshark and CyberChef.