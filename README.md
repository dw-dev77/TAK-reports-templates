<p align="center"><img src="assets/banner.png" alt="TAK Reports Templates — Structured Operational Reporting for the TAK Ecosystem" width="100%"></p>

A collection of XML-based operational reporting templates for [TAK](https://tak.gov), covering tactical, intelligence, logistics, communications, incident response, and other operational requirements.

Designed for practical field use, with structured reporting fields to capture relevant operational information.

<br>

<p align="center"><a href="https://github.com/dw-dev77/ATAK-reports-templates/releases/latest"><img src="https://img.shields.io/github/v/release/dw-dev77/ATAK-reports-templates?display_name=tag&style=for-the-badge" alt="Latest Release"></a>&nbsp;<img src="https://img.shields.io/badge/ATAK-5.6.0%2B-green?style=for-the-badge&color=2E8B57" alt="ATAK">&nbsp;<img src="https://img.shields.io/badge/WinTAK-5.8.0%2B-purple?style=for-the-badge&color=8957E5" alt="WinTAK"></p>

## Intended Use

These templates provide a structured framework for collecting operational information in ATAK and WinTAK. Reports can be reviewed, validated, consolidated, and transferred into applicable organizational, national, or alliance reporting formats.

They are customizable implementations intended to support existing reporting workflows, not replace official procedures or formally adopted reporting forms.

Some templates follow established reporting conventions and terminology. Users should verify applicable requirements against their organization's procedures and doctrine.

## Platform Support

Separate implementations are provided for ATAK and WinTAK, with platform-specific XML structures and field configurations.

| Platform | Versions Tested | Implementation |
| :------- | :-------------- | :------------- |
| ATAK | 5.6.0 - 5.8.0+ | Categorized collections and standalone templates |
| WinTAK | 5.8.0+ | Categorized collections and individual templates |

Both implementations share the same 16-template collection across five operational categories, while accommodating platform-specific capabilities.

## Included Templates

The collection includes **16 operational reporting templates across five categories**, covering a range of operational, intelligence, support, communications, and incident response requirements.

**Operations (4)**

SITREP · SALUTE · CONTACTREP · EVACREP

Operational status, personnel and unit readiness, observations, contact reporting, and evacuation coordination.

**Intelligence (3)**

INTREP · BDAREP · TALON

Intelligence collection, threat observations, damage assessment, and counter-UAS reporting.

**Communications (2)**

COMREP · LINKREP

Communications status, interference and jamming observations, connectivity, link status, and network availability.

**Logistics (3)**

LOGREP · INFRAREP · ROUTEREP

Personnel and equipment readiness, supply requirements, infrastructure condition, utilities, route conditions, and accessibility.

**Hazards (4)**

METHANE · CBRNREP · HAZARDREP · UXO/IED

Major incident and MASCAL reporting, CBRN detection and contamination, hazard assessment, and explosive ordnance reporting based on the 9-Line format.

## Screenshots

### ATAK 5.8.0

Examples of operational reporting templates running in ATAK.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/ATAK-INTREP.jpg" alt="INTREP - Intelligence Report" width="100%">
      <p><b>INTREP</b> - Intelligence collection and assessment</p>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/ATAK-TALON.jpg" alt="TALON - C-UAS Report" width="100%">
      <p><b>TALON</b> - UAS characteristics and threat assessment</p>
    </td>
  </tr>
</table>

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

---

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
2. Copy the complete `<report>...</report>` element corresponding to the desired template, excluding the surrounding `<reports>` category wrapper.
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
