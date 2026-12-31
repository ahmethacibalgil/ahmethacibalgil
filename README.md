# Ahmet Faruk Hacıbalgil

Full-stack and automation engineer in Antalya, Türkiye. I look at how something
actually works, find the piece that is missing, and build it. Sometimes that is a
CRM for a company, sometimes a base library for a young programming language.

## Products

Live, with private source code.

- **[Akış](https://akisapp.cloud)**: B2B SaaS for social media agencies, co-built.
  Takes a video from the shoot to client approval and scheduled Instagram
  publishing. If a publish request times out, it checks whether the post already
  went live before it tries again. It also works out when terrain or buildings will
  block the sun at a shoot, and shows the sun's path over the phone camera.
  *Next.js, TypeScript, Prisma, SQLite, Swift, Python/OpenCV*
- **[ET Inside](https://etinside.net)**: B2B SaaS for small businesses, co-built.
  Appointments, payments, stock, customers and staff in one place. Each tenant is
  isolated in the database with PostgreSQL row-level security, and double bookings
  are blocked by database constraints, tested with 20 requests at the same moment.
  *Next.js, TypeScript, Prisma, PostgreSQL*
- **[Buy Properties in Turkey](https://buypropertiesinturkey.com)**: a property
  website in five languages and the CRM behind it, on one database. WhatsApp
  messages and Meta lead forms arrive in the CRM as leads.
  *Next.js, React Native/Expo, TypeScript, Supabase*

## Open source

- **[blood-cel](https://github.com/ahmethacibalgil/blood-cel)**: engine for CEL, the
  rule language behind Kubernetes admission rules and IAM conditions. Passes all
  2,093 official conformance tests it runs, and was compared with Google's cel-go on
  more than 3 million random expressions.
- **[redcell](https://github.com/ahmethacibalgil/redcell)**: data science from a messy
  CSV file to a trained and saved model, in one package, with no Python at run time.
- **[blood-edict](https://github.com/ahmethacibalgil/blood-edict)**: authorization
  engine. Denies by default, and tests can check a policy against every request in a
  finite model.
- **[blood-tls-client](https://github.com/ahmethacibalgil/blood-tls-client)**: HTTP
  client with browser TLS, HTTP/2 and HTTP/3 fingerprints. Pure core, thin native
  layer.
- **[harun](https://github.com/ahmethacibalgil/harun)**: replays a browser's "Copy as
  cURL" from the terminal with a matching fingerprint. Built on blood-tls-client.
- **[SpatterShot](https://github.com/ahmethacibalgil/spattershot)**: screenshot editor
  for macOS, Windows and Linux that finds and hides secrets on your device.

## Why Blood

These six are written mainly in [Blood](https://github.com/anomalyco/blood), a young
language that has not reached 1.0. I like working at this stage: basic packages are
still missing, and real programs show where the language needs work.

## How I work

- **Find the missing piece.** AI has made writing code cheap. Deciding which building
  block is missing is still engineering work. I build with AI coding agents and say so.
- **Keep the core pure.** Logic stays separate from the network, the disk and native
  code, so it can be tested without them.
- **Fail closed.** If a check can't run, the answer is "no" or "not checked", never
  "fine".
- **Measure, then claim.** My screenshot tool looked good at hiding secrets until I
  measured it: it missed more than a third. I rewrote the rules, and on macOS it now
  covers 91% of the test secrets I had kept aside.
  [The results](https://github.com/ahmethacibalgil/spattershot/blob/main/docs/accuracy.md)
  include what it still misses.

## Tools

Python · TypeScript · SQL · Go · Next.js · React · React Native/Expo · Node.js ·
FastAPI · PostgreSQL · Supabase · Prisma · SQLite · Redis · Docker · Linux

Open to remote work, as a B2B contractor or through an EOR (UTC+3).
[LinkedIn](https://www.linkedin.com/in/ahmethacibalgil/)
