![Smart Speaker and Home Assistance cover](cover.png)

<div align="center">

# Smart Speaker and Home Assistance

**Voice hub with screen and simple physical controls**

![Voice interface](https://img.shields.io/badge/Voice_interface-informational?style=for-the-badge) ![Alexa](https://img.shields.io/badge/Alexa-informational?style=for-the-badge) ![Product design](https://img.shields.io/badge/Product_design-informational?style=for-the-badge)

![Status](https://img.shields.io/badge/Status-Portfolio_Project-blue?style=for-the-badge)

</div>

---

## Overview

A voice hub for the home (Dec 2023): speaker, screen and controls in one friendly object, controlling smart home devices with voice-activated assistance through Alexa or Google Assistant.

## Highlights

- Glanceable device screen plus notification light
- Simple mic, volume and power controls
- Colour variants rendered for different rooms
- Central smart home hub concept

## Tools and methods

| Area | Detail |
|---|---|
| Category | Industrial Design |
| Tools | Voice interface, Alexa, Product design |

## Repository contents

- `cover.png`: project cover (1280 x 640), also the social preview image
- `README.md`: this file
- `meta.txt`: repository description and topics for setup

Source material is drawn from Hafizur Rahman Chowdhury's portfolio. Project images are shown whole and uncropped in the cover.

## Author

**Hafizur Rahman Chowdhury**, Medical Physics and Biomedical Instrumentation Graduate, Tampere University.

- GitHub: https://github.com/zanydruid6
- LinkedIn: https://www.linkedin.com/in/hafizur-rahman-chowdhury-96387b192/
- ORCID: https://orcid.org/0009-0004-8128-5737

Educational and portfolio project. Not a medical device and not for clinical use.

## Block diagram

```mermaid
flowchart LR
 Mic[Microphone] --> Voice[Alexa or Google Assistant]
 Voice --> Hub[Smart home hub]
 Hub --> Dev[Home devices]
 Hub --> Screen[Screen and notification light]
 Ctrl[Mic, volume, power controls] --> Hub
```

Diagram drawn from the components documented above. It is a system block diagram, not a wiring schematic.

## Code

No Arduino sketch is added here, because this is a concept design and no Arduino controller is documented for it.

## Hardware and circuit images

The project image is in `cover.png` at the top of this README, shown whole. Local source note: concept design, no Arduino claimed. Separate binary photo files cannot be pushed through the current GitHub connector text route, so no photo is fabricated here.

## STL file

Smart-Speaker.stl exists in the local Tinkercad collection (6.46 MB binary). It is not pushed here because the ASCII text form is over the 16 MB connector snapshot limit. It needs a normal git push of the binary file.
