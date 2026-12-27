---
title: "Testing"
description: "Test procedures and results."
---

# Testing

No board is built yet, so there are no bench results.

## First power-up

1. With this Slice alone on the Loaf and nothing on its outputs: USB in, then switch the 12 V on, with
   an oscilloscope on +5V. The peak stays under 5.5 V. This once: normally switch the Loaf on first.
   +5V is the net +5VD here. ST asks for the opposite order (UM1956, 7.4.2).
2. VAA and VMID together on the oscilloscope, bridges or 350 Ω resistors on the sockets: switch the 12 V on, off, and off and
   on again within a second, at 10 V and at 5 V excitation. VMID never stands more than 0.3 V above VAA.
   Probe VAA at C35 and VMID at R19, on the side of R64.
3. VMID on the oscilloscope at full bandwidth: 1.65 V without oscillation.
4. One channel with its socket open, then with only SIG− or only SIG+ of a bridge disconnected: the amplifier's output
   (OUT0 at R1) is at 0 V, not at VAA. Until that is seen, keep a terminator in every unused socket.
5. VAA with the eight bridges fitted: 10.0 V within 2 %, and no oscillation at C35.
