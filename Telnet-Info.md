
Here’s why your standalone server + real `telnet` worked “out of the box” even though you never wrote any Telnet‐option parsing:

## Summary

Most modern `telnet` clients automatically **skip** the in-band option negotiation when you connect to **non-standard** ports (anything other than port 23). That means your real `telnet` session never sent the `IAC WILL ECHO`/`IAC WILL SUPPRESS-GO-AHEAD` bytes at all—so your server simply saw the first bytes as `"\r\n"` (or user data) and proceeded normally. In contrast, when you manually injected those three‐byte sequences in your test, your server (which doesn’t strip or respond to Telnet commands) treated them as data, confusing any simple “read until CRLF” logic. Removing them made your mock client behave just like a raw TCP client, matching what real `telnet` does on non-23 ports.

---

## 1. Telnet’s Option Negotiation Basics

* **IAC (255)** starts every Telnet control sequence.
* **WILL (251)** says “I promise to enable this option.”
* **Option 1 (Echo)** and **Option 3 (Suppress-Go-Ahead)** are among the very first options negotiated in a traditional Telnet session ([[Wikipedia](https://en.wikipedia.org/wiki/Telnet?utm_source=chatgpt.com)][1]).
* If neither side implements a Telnet parser, on‐the‐wire sequences like `FF FB 01` will just look like “data.”

## 2. Real `telnet` on Non-Standard Ports

> “When connecting to ports other than the telnet port, telnet does not attempt telnet protocol negotiations. This makes it possible to connect to services that do not support the telnet protocol without making a mess.” ([[Unix & Linux Stack Exchange](https://unix.stackexchange.com/questions/767170/using-telnet-command-without-protocol-negotiation?utm_source=chatgpt.com)][2])

* Connecting to, say, port 8085 with `telnet 127.0.0.1 8085` bypasses all IAC commands.
* Your server thus sees only raw bytes—exactly what your test does once you strip out the negotiation.

## 3. Why Your Manual Injected Bytes Broke the Test

1. **Unrecognized Control Codes**
   Your server’s accept/communication loops were likely waiting for `"\r\n"` or printable text.
2. **No Parser → No Reply**
   A true Telnet implementation would reply with `DO ECHO` (responding to `WILL ECHO`) etc. Yours simply left the bytes in the input stream.
3. **Hang or Crash**
   Subsequent read loops might never see a proper line ending (or treat the control bytes as part of a command), leading to infinite loops or unexpected exceptions.

## 4. Netcat vs. Telnet

* Tools like **`nc` (netcat)** never attempt Telnet negotiation—they’re always an “8-bit clean TCP client” ([[Super User](https://superuser.com/questions/1461609/what-is-the-difference-between-telnet-and-netcat?utm_source=chatgpt.com)][3]).
* Many developers use `nc` instead when they need a truly transparent connection.

---

### Takeaway

* **Production use**: If you ever need to support real Telnet clients on port 23, you’ll need a minimal Telnet‐option‐parser (responding to IAC sequences).
* **Unit tests**: Treat your mock client as a raw TCP peer—omit any IAC negotiation bytes, or else implement a stub parser in your server to consume them.

This is why your real `telnet` invocation “just worked” against your C++ server (no negotiation happened), whereas your first mock client got hung up on unparsed IAC bytes.

[1]: https://en.wikipedia.org/wiki/Telnet?utm_source=chatgpt.com "Telnet"
[2]: https://unix.stackexchange.com/questions/767170/using-telnet-command-without-protocol-negotiation?utm_source=chatgpt.com "Using telnet command without protocol negotiation"
[3]: https://superuser.com/questions/1461609/what-is-the-difference-between-telnet-and-netcat?utm_source=chatgpt.com "What is the difference between telnet and netcat? - Super User"