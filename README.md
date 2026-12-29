<p align="center">
  <img src="assets/banner.png"
       alt="TAK Reports Templates — Structured Operational Reporting for the TAK Ecosystem"
       width="100%">
</p>

A collection of XML-based operational reporting templates for [TAK](https://tak.gov), covering tactical, intelligence, logistics, communications, incident response, and other operational requirements.

Designed for practical field use, with structured reporting fields to capture relevant operational information.

[![Latest Release](https://img.shields.io/github/v/release/dw-dev77/ATAK-reports-templates?display_name=tag&style=for-the-badge)](https://github.com/dw-dev77/ATAK-reports-templates/releases/latest)
![ATAK](https://img.shields.io/badge/ATAK-5.6.0%2B-green?style=for-the-badge&color=2E8B57)
![WinTAK](https://img.shields.io/badge/WinTAK-5.8.0%2B-purple?style=for-the-badge&color=8957E5)

## Intended Use

These templates are designed as a structured field-data collection framework for ATAK and WinTAK. 
They support the collection of operational information that can subsequently be reviewed, validated, consolidated, and transferred into applicable organizational, national, or alliance reporting formats.

The templates are customizable implementations intended to support operational reporting workflows. They do not replace official reporting procedures or constitute formally adopted military reporting forms.

Some templates draw on established reporting conventions and terminology. Users should verify applicable reporting requirements against their organization's procedures and doctrine.

## Platform Support

Separate implementations are provided for ATAK and WinTAK, with platform-specific XML configurations and field adaptations.

| Platform | Version Tested | Implementation |
| :--- | :--- | :--- |
| ATAK | 5.6.0 - 5.8.0 | Five custom categories and standalone XML templates |
| WinTAK | 5.8.0 | Five custom categories |

**Categories**

| Category | Templates |
| :--- | :--- |
| Operations | SITREP, SALUTE, CONTACTREP, EVACREP |
| Intelligence | INTREP, BDAREP, TALON |
| Communications | LINKREP, COMREP |
| Logistics | LOGREP, INFRAREP, ROUTEREP |
| Hazards | METHANE, CBRNREP, HAZARDREP, UXO/IED |

Both implementations follow consistent reporting structures and information requirements, while accommodating differences in platform capabilities.

## Maintenance

Beginning with release **3.1.0**, the WinTAK template collection will be maintained as a stable baseline. Future development and new template additions will primarily target ATAK.

## Included Templates

| Template | Description |
| :--- | :--- |
| **SITREP** | Situation report covering operational status, unit readiness, and mission progress. |
| **CONTACTREP** | Contact reporting, including location, contact characteristics, observed activity, actions taken, and outcome. |
| **SALUTE** | Standard observation report (Size, Activity, Location, Unit, Time, Equipment). |
| **INTREP** | Intelligence reporting, including observations, collection information, analytical assessments, and Admiralty Code ratings. |
| **BDAREP** | Battle damage assessment covering physical damage, functional status, affected capabilities, collateral effects, and assessment confidence. |
| **TALON** | C-UAS reporting covering UAS characteristics, activity, location, control links, altitude, payload, and other observations. |
| **COMREP** | Communications observations, including frequencies, signal characteristics, direction of arrival, interference, and suspected or confirmed jamming. |
| **LINKREP** | Communications link status, covering affected nodes, transport media, connectivity, signal quality, and operational impact. |
| **LOGREP** | Logistics reporting covering personnel, supplies, equipment readiness, and structured resupply requests with up to five line items. |
| **METHANE** | Major incident reporting covering incident identification, hazards, access, emergency services, resources, and MASCAL casualty counts. |
| **EVACREP** | Evacuation reporting covering evacuation scope, affected populations, movement status, transport, routes, reception facilities, assistance requirements, and coordination. |
| **CBRNREP** | CBRN incident reporting, including hazard detection, agent identification, contamination, exposure, and protective measures. |
| **HAZARDREP** | Hazard reporting covering hazard identification, severity, exposure, affected areas, operational impact, protective measures, response coordination, and monitoring requirements. |
| **UXO/IED** | Explosive hazard reporting based on the 9-Line format. |
| **INFRAREP** | Infrastructure status, including operational condition, utilities, accessibility, hazards, capacity, and support requirements. |
| **ROUTEREP** | Route assessment covering condition, accessibility, trafficability, restrictions, obstacles, and environmental hazards. |

## Screenshots

### ATAK 5.8.0

Examples of the templates running in ATAK.

| INTREP - Intelligence Report | LOGREP - Logistics Report |
| :---: | :---: |
| ![INTREP](screenshots/ATAK-INTREP.jpg) | ![LOGREP](screenshots/ATAK-LOGREP.jpg) |
| Structured reporting and collection information | Custom measurement units |

| ROUTEREP - Route Assessment | TALON - C-UAS Report |
| :---: | :---: |
| ![ROUTEREP](screenshots/ATAK-ROUTEREP.jpg) | ![TALON](screenshots/ATAK-TALON.jpg) |
| Multi-select categories | Altitude and payload assessment |

### WinTAK 5.8.0

Examples of the templates running in WinTAK.

| SITREP | BDAREP |
| :---: | :---: |
| ![SITREP](screenshots/WINTAK-SITREP.jpg) | ![BDAREP](screenshots/WINTAK-BDAREP.jpg) |
| Situation report | Battle damage assessment |

| COMREP | UXO / IED |
| :---: | :---: |
| ![COMREP](screenshots/WINTAK-COMREP.jpg) | ![UXO/IED](screenshots/WINTAK-UXOIED.jpg) |
| Communications report | 9-Line UXO report |

## Installation

These templates require the `Reports` plugin.

### ATAK

1. Ensure the **Reports plugin** is installed and enabled.

2. **Categorized templates:** Copy the category XML files into:

   ```text
   /sdcard/atak/tools/reports/templates/
   ```

3. **Standalone templates:** Copy individual report `.xml` files into the `custom` subdirectory:

   ```text
   /sdcard/atak/tools/reports/templates/custom/
   ```

4. Open the Reports plugin and select the desired report template.

### WinTAK

1. Ensure the **Reports plugin** is installed and enabled.
2. Copy the WinTAK category XML files into:

   ```text
   %APPDATA%\WinTAK\Surveillance\Templates\
   ```

3. Restart WinTAK.
4. Open the Reports interface and verify that the five custom categories are displayed.

**Note:** ATAK and WinTAK use different XML structures and platform-specific field configurations. Their templates are not directly interchangeable.

## Custom Templates

See [**CUSTOM-TEMPLATE-GUIDE.md**](examples/CUSTOM-TEMPLATE-GUIDE.md) for separate ATAK and WinTAK examples covering field types, sections, selection controls, geospatial inputs, measurement units, and platform-specific configurations.

Custom templates should be tested in their intended platform and version.

## Testing and Compatibility

All templates have been loaded and tested in the platform versions listed above.

Testing covers:

- Template loading and display.
- Field rendering and interaction.
- Selection controls and multi-select functionality.
- Geospatial inputs and map interaction, where supported.
- Numeric inputs and measurement units.
- Report submission, export, and sharing.
- WinTAK category persistence after application restart.

XML well-formedness alone does not establish runtime compatibility.

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Ensure XML files are well-formed and special characters are escaped.
4. Test changes in the intended platform and version.
5. Submit a Pull Request.

## License

Distributed under the [MIT License](LICENSE).
