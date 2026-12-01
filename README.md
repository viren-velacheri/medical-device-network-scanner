# Medical Device Network Scanner

An early prototype of a Raspberry Pi tool that discovers devices on a network and builds an inventory of them. The goal was to help hospitals find every medical device on their network for security tracking.

Started during a summer 2020 research fellowship at UT Austin.

## Status

This repository holds the first prototype. Without access to a hospital network, it was developed and tested on a home Wi-Fi network. The script currently:

- Reports the current wireless network
- Captures a sample of packets with `tshark`
- Extracts the addresses seen in that capture

Later work in the fellowship extended this toward classifying device vendors and generating an inventory with IP addresses, MAC addresses and device details.

## Running it

Requires Python 3, `tshark` (Wireshark) and root access for packet capture.

```
pip install wireless sh pyshark scapy
sudo python3 findAllDevices.py
```

The capture interface is set to `en1` in the script. Change it to match your machine.

## Tools

Python, Raspberry Pi, tshark, Scapy
