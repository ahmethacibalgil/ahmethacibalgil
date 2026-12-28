# Ahmet Faruk Hacıbalgil

Software engineer in Antalya, Türkiye. I work on networking, security and
developer tools, mostly on the layer other software is built on.

## How I work

- **Keep the core pure.** Logic stays separate from the network, the disk and
  native code, so it can be tested without them.
- **Fail closed.** If a check can't run, the answer is "no" or "not checked",
  never "fine".
- **Measure, then claim.** My screenshot tool looked good at hiding secrets
  until I measured it: it missed more than a third. I rewrote the rules and
  published [the results, including what it still misses](https://github.com/ahmethacibalgil/spattershot/blob/main/docs/accuracy.md).

## Packages and tools

- **[blood-edict](https://github.com/ahmethacibalgil/blood-edict)**:
  authorization engine. Denies by default, and tests can check a policy against
  every request in a finite model.
- **[blood-tls-client](https://github.com/ahmethacibalgil/blood-tls-client)**:
  HTTP client with browser TLS, HTTP/2 and HTTP/3 fingerprints. Pure core, thin
  native layer.
- **[harun](https://github.com/ahmethacibalgil/harun)**: replays a browser's
  "Copy as cURL" from the terminal with a matching fingerprint. Built on
  blood-tls-client.
- **[SpatterShot](https://github.com/ahmethacibalgil/spattershot)**: screenshot
  editor for macOS, Windows and Linux that finds and hides secrets on your device.

## Why Blood

These four are written mainly in [Blood](https://github.com/anomalyco/blood), a
young language that has not reached 1.0. I like working at this stage: basic
packages are still missing, and real programs show where the language needs work.

## Also

Python · TypeScript · Go · Node.js · React · SQLite · Docker · Linux

[LinkedIn](https://www.linkedin.com/in/ahmethacibalgil/)
