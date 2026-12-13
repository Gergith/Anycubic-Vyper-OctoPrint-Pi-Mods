# Anycubic-Vyper-OctoPrint-Pi-Mods
A list of all the mods I've printed or done to my Anycubic Vyper
Also a list of how I've customized my OctoPrint

Anycubic Vyper Platform Guide:
https://www.thingiverse.com/thing:5219287/comments

OctoPrint:

I wanted it to control the light. So I set it up to send "M355 S1", which turns on the printer, when I connect to it via USB. Also when it starts a print. I've also made it turn off the light when it disconnects on purpose.
I also wanted to add the buttons into the Control page.
Edited config.yaml to include:
```YAML
controls:
- children:
  - commands:
    - M355 S1
    input: []
    name: Light On
  - commands:
    - M355 S0
    input: []
    name: Light Off
  layout: horizontal
  name: Vyper Light
```
