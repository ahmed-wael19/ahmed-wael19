[← Ahmed Wael](../README.md)

# Project notes

Six engineering decisions from my projects. These walkthroughs describe the designs and their current limits. 

## NOX 8.1

**Python · Tkinter · WebSocket**

“أنا خارج” means “I’m heading out.” The phrase says nothing about which devices are available or which ones are already off. NOX uses a selected environment, recent interactions and device state to interpret the request.

```mermaid
flowchart LR
  A[Request and context] --> B{Capability available?}
  B -->|Yes| C[Call tool]
  C --> D[Inspect result]
  D --> E[Choose next step]
  B -->|No| F[Handle missing capability]
```

The assistant includes device discovery, an action log and a rule-based fallback. I can select between four environments. Automatic location recognition and dedicated hardware are future work.

## COMFLEX AI Company

**Local application · 12 AI roles · Human review**

I run an imported sneaker business. A promotion that sounds good can still fail if the advertised sizes are unavailable. I designed a workspace where several roles examine the same question and I review their recommendations together.

| Example review | Question |
| --- | --- |
| Availability | Which sizes could we offer? |
| Commercial terms | Does the offer still make sense after shipping and commissions? |
| Customer communication | What exactly can we promise? |

The prototype supports analysis. Connecting the roles to live business tools is ongoing work.

## HORUS Extinguisher

**Hardware and software lead · 13-person team · ESP32, C++, PlatformIO**

I integrated three flame sensors, servo aiming and joystick override in an experimental acoustic fire suppression system. A practical challenge was distinguishing servo jitter from power instability. I investigated both and documented the wiring for the team. The project is an engineering experiment, with no claim of certified fire protection.

## Mirror Studio Foundation

**React · TypeScript · Manufacturing**

A mirror design has to answer two different questions. How much will it cost to make, and what geometry will the workshop need?

```mermaid
flowchart TD
  A[Reference image and measurements] --> B[Design preview]
  B --> C[Material waste and margin]
  B --> D[Glass, backing and LED contours]
  C --> E[Quote]
  D --> F[DXF or SVG]
```

The estimator accounts for material waste and target margins. The exporter can separate glass, backing and optional LED channels. Physical cutting tests are still pending.

## Reflet

**React · TypeScript · Express**

Reflet covers the customer side of custom mirror orders. Customers submit an image and description, then follow the order status. Staff can import catalog items in batches, update the status and preview customer messages. I developed this as a separate storefront from the workshop application.

## ICPC Excellence

**Study planning · Codeforces · C, C++ and Python**

I wanted to keep the lesson, problem sheet and code editor in the same study session. The workspace turns playlists into a schedule, tracks completed problems and keeps notes, analytics and AI coaching together.

The local runner accepts interactive input while a program is running. That lets me practice input-driven problems without relying on a hosted compiler.

[Browse my separate practice repository →](https://github.com/ahmed-wael19/zero-to-icpc-horus)
