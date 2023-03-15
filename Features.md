**!! Be aware that this Wiki is an _incomplete_ mirror of the official documentation. To access the full documentation click [here](https://z-soar.readthedocs.io/en/latest/). !!**

Z-SOAR features
==============

Z-SOAR is currently still in early development. The following features are **_planned_** for the final release:

- Get detections from various sources (called 'integrations') and
  forward them to Znuny/OTRS

- Provide context for tickets by getting information from various
  sources ('integrations') and adding them to the ticket. All this can be controlled on case-to case basis using 'playbooks'.

- Using playbooks it is also possible to automate actions on tickets. For
  example, if a ticket is deemed to be a false positive, it can be closed automatically or if a ticket is deemed to be a real incident, it can be escalated to a higher level of support.

- Z-SOAR is designed and build to be easily extensible. It is possible to
  add new integrations or playbooks to Z-SOAR with minimal effort.

Available Integrations
==============

- Elastic SIEM
    - Enables fetching new detection alerts from Elastic SIEM
    
- IBM QRadar SIEM
    - Enables fetching new Offenses from a QRadar appliance.
    - Allows context enriching for an Offense

- VirusTotal Threat Intelligence
    - Allows context enrichment from VirusTotal via its official API.

As stated, Z-SOAR is currently in heavy development, so more integrations and or features are developed.

Integration missing? Make a feature request and/or [contribute](https://z-soar.readthedocs.io/en/latest/contributing.html).    

