# Intro
The following docs are for the Malicious Cable Detector by O.MG, which [can be purchased here](https://o.mg.lol/) and the [intro video can be found here](https://www.youtube.com/watch?v=ACII7ijwdkk). 

The Malicious Cable Detector by O.MG allows you to detect malicious cables and block data while charging. It is easy to use: plug just the cable into the detector, then the detector into your computer's USB port. LED activity indicates signs of life!

The Detector analyzes cable behavior 200,000 times per second. And with mod-friendly firmware and hardware, you can extend the functionality. Using Arduino IDE and the 6 pin AVR ISP header, you can use standard inexpensive programmers to mod your firmware. The solder jumpers allow you to enable serial output, and to select between data blocking or data passthrough.



# Basic Use
1. Plug a cable into the Malicious Cable Detector (just the cable!)
1. Plug the detector into a computer. 
1. There will be an initial LED pulse to indicate successful power on
1. The LED will indicate signs of life inside the cable. Different malicious cables will have different LED signatures. 



### Charging & Data Blocker Notes: 

Charging is designed for 500-900mA.

All data is blocked by the Detector. A hardware modification is required to remove this (See Advanced Usage). The microcontroller does not have the physical connectivity required to communicate on the USB lines, even with firmware modification. 



### LED Indicator Notes: 

LED activity indicates that there are active components inside the cable. Some legitimate cables have active components inside the cable, such as the MFi chips inside of Apple cables. The Detector has some software filtering to prevent these cables from creating false positives. If you would like to alter these filters, please see the Advanced Usage section.

The Detector is extremely sensitive and works best on clean power sources that are usually found on laptop/desktop USB power sources. USB power sources from battery packs, wall adapters, car chargers, etc tend to be "dirty". They will usually work fine, but can cause sensitivity problems. 

### Support & Contributing to the Project: 

If you have questions or would like to contribute to the project, please use this [Slack Invite](https://join.slack.com/t/o-mg/shared_invite/enQtODkzMTM5NzE1ODE0LTY1ZTNhOWRjNGFlNWQ1MmIxYzhhOTUzMzE2ODQwMGNhMDEzMjJjNzQ0MDYyZTQ5YTE5YzM3YTE2NjQ0NGViOWQ) and join the #omg-detector-support channel. 



# Advanced 
<under construction, please join the slack channel if you want immediate info> 
### Hardware Mods: 

Toggle the Data Blocker or Passthrough functionality. 

Serial output

### Firmware Mods: 

Filters

Detection Patterns

Latching, etc.