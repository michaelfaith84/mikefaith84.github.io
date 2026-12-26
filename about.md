---
layout: default
title: About
permalink: /about/
---

My name is Michael Paul Faith.

I've done a lot of strange things in my life.

These days I work for a well known biohacking company.

---

### What do I do?

I contribute to some open source projects, develop tools to simplify complex tasks, and generally try not to get too derailed.

#### RFID Related

- [Reverse engineered the Password/PACK workings of the GTU/UG4 magic card](https://forum.dangerousthings.com/t/ug4-and-the-pack/28230)
- [Built an appliance](/2026/06/29/apparently-im-pack-man/#molock) to bypass PACK based credential vendor locking
- Reverse engineered NXP's ISO15693 MUA documentation error solving a long standing tech debt issue re: ICODE DNA while enabling NTAG5 development
  - Added functionality to an old product
  - Enabled a new product (soon to be two) to reach market
- Developed a [cross-platform, desktop application](https://github.com/dangerous-tac0s/global_platform_gui_qt) to simplify smartcard management to lower the access barrier of hardware credentials
- [NFC Identifier](https://play.google.com/store/apps/details?id=com.dangerousthings.nfcidentifier&hl=en_US) - this helps people understand their NFC credentials v. my employer's product offerings.
- [Flipper Wedge](https://github.com/DangerousThings/flipper-wedge) allows people to pipe RFID/NFC transponder UID(s) to paired/connected computers
- Explored novel methods of RFID chip extraction
- [NDEF Commander](https://play.google.com/store/apps/details?id=com.dangerousthings.ndefcommander) - Allows phones to read/write to sector 1 (ie, NTAGi2c 2k; respect the PAK) and also launch MIME records adding the ability to serve things like audio and the like from transponders
- [Magic Commander](https://play.google.com/store/apps/details?id=com.dangerousthings.magiccommander) - Allows Android phones to configure some magic transponders including the UG4/UMC--a first.
- [UMC/UG4 v2 Exploration](/2026/12/11/ug4-06a0-v2-overview)

#### Software/Design

- DT Design System: provides a harmonized, cross platform experience
- DT Storefront Migration from Woocommerce to React on Shopify
- Current [DT Partner Map](https://map.dangerousthings.com): self-managed partner listings

### Misc Hardware

- Suggested an antenna geometry change that allowed our engineer to to make an antenna compatible with COB packages
- Identified the failure mode of the VivoKey Thermo by using a Sous Vide to hold body temperature. This is now standard testing.
- Automated QC process for in house kitted chip implants

#### Biohacking Related

- Explored categorizing biomagnets by field response through a geometric lense
- Explored and refined categorization and sorting of implants based on use case
- Collaborated in the development of aesthetic, glowing, silicone implants
- Pioneered repeatable methods of extracting chips from [dual-interface](https://forum.dangerousthings.com/t/flexsecure-452-mfp-now-available/28772) and Felica credentials for implant conversion
- [UHF Implant Researach](https://git.dngr.us/MikeFaith/UHF-Implant-Viability-Exploration)

#### Open Source Contributions

- [Proxmark3](https://github.com/rfidresearchgroup/proxmark3) - RFID Research Tool
  - PACK fixes ([3361](https://github.com/RfidResearchGroup/proxmark3/pull/3361)/[3404](https://github.com/RfidResearchGroup/proxmark3/pull/3404)/[3407](https://github.com/RfidResearchGroup/proxmark3/pull/3407))
  - Booster board/field enhancer detection ([3099](https://github.com/RfidResearchGroup/proxmark3/pull/3099)/[3100](https://github.com/RfidResearchGroup/proxmark3/pull/3100))
  - ISO15693 inventory broadcast enhancements ([3369](https://github.com/RfidResearchGroup/proxmark3/pull/3369))
  - New version of the UMC explored and documented ([4107](https://github.com/RfidResearchGroup/proxmark3/pull/4107))
  - umc_tool configuration script ([4111](https://github.com/RfidResearchGroup/proxmark3/pull/4111))

- [Evennia](https://www.evennia.com/) - Python Based MU\* Platform
  - Live typing reporting as a social interaction enhancement ([3510](https://github.com/evennia/evennia/pull/3510))
  - NAWS driven terminal content reformatting ([3498](https://github.com/evennia/evennia/pull/3498)/[3941](https://github.com/evennia/evennia/pull/3914))
  - True color support ([3424](https://github.com/evennia/evennia/pull/3494))
  - Inventory stacking ([3420](https://github.com/evennia/evennia/pull/3420))
  - Ability to view an accounts "last login" datetime ([3261](https://github.com/evennia/evennia/pull/3261))

#### Right to Repair

- Gardyn
  - Increased awareness with teardown
  - Found a replacement pump the fraction of the OEM price

#### Misc

- [Mountain Project](https://mountainproject.com) - Increased availability of local climbing beta for Bellingham, WA
- [Community Biohacking Map](https://biohackingmap.com)
- [MIDI Commander](https://play.google.com/store/apps/details?id=com.dangerousthings.midicommander) - A mobile app that lets you create/edit MIDI music from existing audio files
