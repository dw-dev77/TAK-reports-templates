<p align="center"><img src="assets/banner.png" alt="TAK Reports Templates — Structured Operational Reporting for the TAK Ecosystem" width="100%"></p>

A collection of XML-based operational reporting templates for [TAK](https://tak.gov), covering tactical, intelligence, logistics, communications, incident response, and other operational requirements.

Designed for practical field use, with structured reporting fields to capture relevant operational information.

[![Latest Release](https://img.shields.io/github/v/release/dw-dev77/ATAK-reports-templates?display_name=tag&style=for-the-badge)](https://github.com/dw-dev77/ATAK-reports-templates/releases/latest)
![ATAK](https://img.shields.io/badge/ATAK-5.6.0%2B-green?style=for-the-badge&color=2E8B57)
![WinTAK](https://img.shields.io/badge/WinTAK-5.8.0%2B-purple?style=for-the-badge&color=8957E5)

## Intended Use

These templates provide a structured framework for collecting operational information in ATAK and WinTAK. Reports can be reviewed, validated, consolidated, and transferred into applicable organizational, national, or alliance reporting formats.

They are customizable implementations intended to support existing reporting workflows, not replace official procedures or formally adopted reporting forms.

Some templates follow established reporting conventions and terminology. Users should verify applicable requirements against their organization's procedures and doctrine.

## Platform Support

Separate implementations are provided for ATAK and WinTAK, with platform-specific XML structures and field configurations.

| Platform | Versions Tested | Implementation                                      |
| :------- | :-------------- | :-------------------------------------------------- |
| ATAK     | 5.6.0+          | Categorized collections and standalone templates    |
| WinTAK   | 5.8.0           | Categorized collections and individual template support |

**Template Categories**

| Category       | Templates                            |
| :------------- | :----------------------------------- |
| Operations     | SITREP, SALUTE, CONTACTREP, EVACREP  |
| Intelligence   | INTREP, BDAREP, TALON                |
| Communications | LINKREP, COMREP                      |
| Logistics      | LOGREP, INFRAREP, ROUTEREP           |
| Hazards        | METHANE, CBRNREP, HAZARDREP, UXO/IED |

Both implementations follow consistent reporting principles while accommodating platform-specific capabilities.

## Included Templates

The collection currently includes **16 templates across five operational categories**.

### Operations

| Template       | Description                                                                               |
| :------------- | :---------------------------------------------------------------------------------------- |
| **SITREP**     | Operational situation, unit readiness, and mission progress.                              |
| **SALUTE**     | Structured observation reporting: Size, Activity, Location, Unit, Time, and Equipment.    |
| **CONTACTREP** | Contact location, characteristics, activity, actions, and outcome.                        |
| **EVACREP**    | Evacuation scope, affected populations, movement, transport, reception, and coordination. |

### Intelligence

| Template   | Description                                                                                                |
| :--------- | :--------------------------------------------------------------------------------------------------------- |
| **INTREP** | Intelligence observations, collection details, analytical assessments, and Admiralty Code ratings.         |
| **BDAREP** | Physical damage, functional status, affected capabilities, collateral effects, and assessment confidence.  |
| **TALON**  | C-UAS observations covering UAS characteristics, activity, location, control links, altitude, and payload. |

### Communications

| Template    | Description                                                                                                         |
| :---------- | :------------------------------------------------------------------------------------------------------------------ |
| **COMREP**  | Communications observations, frequencies, signal characteristics, interference, and suspected or confirmed jamming. |
| **LINKREP** | Communications link status, connectivity, transport media, signal quality, and operational impact.                  |

### Logistics

| Template     | Description                                                                                         |
| :----------- | :-------------------------------------------------------------------------------------------------- |
| **LOGREP**   | Personnel, supplies, equipment readiness, and structured resupply requests.                         |
| **INFRAREP** | Infrastructure condition, utilities, accessibility, capacity, hazards, and support requirements.    |
| **ROUTEREP** | Route condition, accessibility, trafficability, restrictions, obstacles, and environmental hazards. |

### Hazards

| Template      | Description                                                                                                                          |
| :------------ | :----------------------------------------------------------------------------------------------------------------------------------- |
| **METHANE**   | Major incident reporting covering incident identification, hazards, access, emergency services, resources, and casualty information. |
| **CBRNREP**   | CBRN detection, agent identification, contamination, exposure, and protective measures.                                              |
| **HAZARDREP** | Hazard identification, severity, exposure, affected areas, operational impact, and response coordination.                            |
| **UXO/IED**   | Explosive hazard reporting based on the 9-Line format.                                                                               |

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

The **Reports plugin** must be installed and enabled.

### ATAK

Choose one of the following installation methods:

**Option 1 - Categorized templates**

Copy the category XML files into:

```text
/sdcard/atak/tools/reports/templates/
```

**Option 2 - Standalone templates**

Copy individual report XML files into the `custom` subdirectory:

```text
/sdcard/atak/tools/reports/templates/custom/
```

After installation, open the Reports plugin and select the desired template.

### WinTAK

Choose one of the following installation methods:

**Option 1 - Categorized templates**

Copy the supplied WinTAK category XML files into:

```text
%APPDATA%\WinTAK\Surveillance\Templates\
```

**Option 2 - Individual templates**

To install individual templates instead of entire categories:

1. Open the desired category XML file.
2. Copy the complete <report>...</report> element corresponding to the desired template, excluding the surrounding `<reports>` category wrapper.
3. Paste it into `custom.xml` in:

   ```text
   %APPDATA%\WinTAK\Surveillance\Templates\
   ```

   Create `custom.xml` if it does not already exist. If it does, add the template inside the existing `<reports>` root element rather than creating another root element.

After installation, restart WinTAK and open the Reports interface to verify that the templates are available.

**Note:** ATAK and WinTAK use different XML structures and platform-specific configurations. Their templates are not directly interchangeable.

## Custom Templates

See the [**Custom Template Guide**](examples/CUSTOM-TEMPLATE-GUIDE.md) for ATAK and WinTAK examples covering field types, sections, selection controls, geospatial inputs, measurement units, and platform-specific configurations.

Test custom templates in their intended platform and version.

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

## Maintenance

Beginning with release **3.1.0**, the WinTAK collection will be maintained as a stable baseline. Future development and template additions will primarily target ATAK.

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Ensure XML files are well-formed and special characters are escaped.
4. Test changes in the intended platform and version.
5. Submit a pull request.

## License

Distributed under the [MIT License](LICENSE).
