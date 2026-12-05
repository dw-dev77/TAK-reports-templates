# Custom Template Examples

This guide provides platform-specific examples of custom report templates for ATAK and WinTAK. Each implementation demonstrates the available field types and structural elements used to create custom reporting forms.

The XML definitions are platform-specific and are not directly interchangeable. Use the appropriate implementation as a starting point for your target platform.

---

## ATAK - Reports Plugin

The ATAK example uses the XML structure supported by the ATAK Reports plugin. It demonstrates nested sections, field configuration, geospatial inputs, measurement units, formulas, and selection controls.

### Demonstrated Fields

| Field Type | Description |
|---|---|
| `string` | Free-text input |
| `time` | Time input |
| `dateTime` | Date and time input |
| `geometry` | Geospatial point or geometry selection |
| `rangeBearing` | Range and bearing input |
| `rangeBearingLine` | Line relationship between two geometry fields, configured using source and destination field references |
| `route` | Route definition |
| `number` | Numeric input |
| `number` with `unitOptions` | Numeric input with selectable measurement units |
| `formula` | Formula-based field |
| `checkbox` | Checkbox selection |
| `dropdown` | Single-selection dropdown |
| `radio` | Single-selection radio buttons |

### Example XML

```xml
<?xml version='1.0' encoding='UTF-8' standalone='yes'?>
<report type='CUSTOM' title='Custom Template Example' visibilityStatus='false' delimiter='
' userCallsign='' userDescription='' dateTime='' dateTimeDescription='' location='' locationDescription='' tags='' showOptions='false' showTags='false' eventScale='' scaleDescription='' importance='' status='None' id='custom_example'>

    <!-- Main Template Section -->
    <section title='Main Section' role='All' id='template_main' selected='false'>

        <!-- Nested Sections -->

        <section title='Optional Section' role='All' id='template_optional_section' selected='false'>
            <option type='string' required='false' title='Optional Text Field' value='' id='template_optional_text'/>
        </section>

        <section title='Required Section' role='All' id='template_required_section' selected='false'>
            <option type='string' required='true' title='Required Text Field' value='' id='template_required_text'/>
        </section>

        <!-- Date and Time Fields -->

        <option type='time' required='false' title='Time Field' value='' id='template_time'/>
        <option type='dateTime' required='false' title='Date and Time Field' value='' id='template_datetime'/>

        <!-- Geospatial Fields -->

        <option type='geometry' required='false' title='Location / Geometry Field' value='' id='template_geometry' drawMapItem='false'/>
        <option type='rangeBearing' required='false' title='Range and Bearing Field' value='' id='template_range_bearing'/>
        <option type='route' required='false' title='Route Field' value='' id='template_route'/>

        <!-- Numeric and Measurement Fields -->

        <option type='number' required='false' title='Number Field' value='' id='template_number'/>
        <option type='number' required='false' title='Number Field with Custom Units' value='' unitOptions='&#34;unit one&#34;,&#34;unit two&#34;' id='template_number_units'/>

        <!-- Formula Field -->

        <option type='formula' required='false' title='Formula Field' value='no pattern' id='template_formula'/>

        <!-- Selection Fields -->

        <list title='Multi-Select Checkboxes' required='false' multiple='true' type='checkbox'>
            <option type='checkbox' value='false' required='' selected='false' title='Checkbox One'/>
            <option type='checkbox' value='false' required='' selected='false' title='Checkbox Two'/>
        </list>

        <list title='Single-Select Dropdown' type='dropdown' required='false'>
            <option type='checkbox' value='false' required='' selected='false' title='Option One'/>
            <option type='checkbox' value='false' required='' selected='false' title='Option Two'/>
        </list>

        <list title='Single-Select Radio Buttons' multiple='false' type='radio' required='false'>
            <option type='checkbox' value='false' required='' selected='false' title='Radio One'/>
            <option type='checkbox' value='false' required='' selected='false' title='Radio Two'/>
        </list>

    </section>
</report>
```

### Structural Elements

ATAK report definitions support additional structures for organizing more complex reporting forms.

- **Nested selectable sections:** A `<section>` with `id="checkbox"` can be placed inside a `<list>` to represent a selectable section containing its own fields or nested lists. This supports hierarchical selection structures.
- **Role-based sections:** Sections can use `role="All"` or `role="Admin"` to distinguish different portions of a report. Bundled examples use this structure for collector and administrative portions. Do not assume that the `role` attribute alone provides an access-control boundary.
- **Nested lists and sections:** Lists can contain sections, and those sections can contain further fields or lists. This allows more complex reporting structures, but excessive nesting can make forms harder to use on smaller devices.
- **Multiple reports:** A `<reports>` root element can contain multiple `<report>` definitions. In ATAK, this structure can be used to organize multiple report templates into a custom category.

### Additional ATAK Structures

The following examples demonstrate additional structures found in bundled ATAK report definitions.

**Selectable Nested Sections**

A section with `id="checkbox"` can be placed inside a list to create a selectable section containing additional fields.

```xml
<list title="Surveillance Mode">
    <section id="checkbox" title="Fixed">
        <option type="geometry" title="Location"/>
        <option type="rangeBearing" title="Range and Bearing"/>
        <option type="string" title="Description"/>
    </section>
    <section id="checkbox" title="Vehicle">
        <option type="string" title="Vehicle Description"/>
    </section>
</list>
```

**Role-Based Sections**

Sections can be assigned different roles to distinguish portions of a report.

```xml
<section title="Collector Portion" role="All">
    <option type="string" title="Collection Details"/>
</section>

<section title="Agent Portion" role="Admin">
    <option type="string" title="Assessment"/>
</section>
```

**Range and Bearing Line**

The `rangeBearingLine` field references two geometry fields using their IDs.

```xml
<section title="Locations">
    <option id="launchRecovery" type="geometry" title="Launch Location"/>
    <option id="closestAirport" type="geometry" title="Closest Airport"/>

    <option type="rangeBearingLine"
            prompt="Select launch location and then select closest airport"
            source="launchRecovery"
            destination="closestAirport"/>
</section>
```

**Report-Level Warning**

A report definition can include a `warning` attribute for additional instructions or handling notices.

```xml
<report type="Custom"
        warning="Example warning message.">
    <section title="Report Information" role="All">
        <option type="string" title="Description"/>
    </section>
</report>
```

### Additional Attributes

The following attributes appear in bundled ATAK report definitions:

| Attribute | Used with | Description |
|---|---|---|
| `warning` | `<report>` | Defines a report-level warning message. |
| `prompt` | `rangeBearingLine` | Provides instructions associated with the input. |
| `source` | `rangeBearingLine` | References the ID of the source geometry field. |
| `destination` | `rangeBearingLine` | References the ID of the destination geometry field. |
| `constraint` | `dateTime` | Additional date/time constraint. Exact syntax and behavior should be verified. |
| `unitOptions="Zulu"` | `dateTime` | Observed on date/time fields in bundled examples; exact behavior should be verified. |
| `id` | Fields / sections | Identifies an element and can be used to reference geometry fields from `rangeBearingLine`. |
| `multiple="true"` | `<list>` | Configures a list for multiple selections. |

---

## WinTAK - Custom Reports

The WinTAK example uses the custom report XML structure exported by WinTAK. It demonstrates section-based report organization, list options, standalone checkboxes, and the field types available in the exported custom report definition.

### Demonstrated Fields

| Field Type | Description |
|---|---|
| `string` | Free-text input |
| `time` | Time input |
| `dateTime` | Date and time input, with configurable display format using the `format` attribute |
| `geometry` | Geospatial location selection |
| `number` | Numeric input |
| `number` with `unitOptions` | Numeric input with selectable measurement units |
| `rangeBearing` | Range and bearing input |
| `route` | Route definition |
| `checkbox` | Standalone checkbox |
| `list` | Grouped selection options |
| `list` with `multiple="true"` | Multi-select list |

### Example XML

```xml
<report type="Custom">
    <section title="Section Title" invert="False" role="All">

        <!-- Single-Select List -->

        <list title="Options Title" required="false">
            <option title="Option One" required="false" type="string" />
            <option title="Option Two" required="false" type="string" />
        </list>

        <!-- Multi-Select List -->

        <list title="Multi-Select Options Title" required="false" multiple="true">
            <option title="Option One" required="false" type="string" />
            <option title="Option Two" required="false" type="string" />
        </list>

        <!-- Standalone Checkbox -->

        <option type="checkbox" required="false" title="Checkbox Title" />

        <!-- Date and Time Fields -->

        <option format="MM dd yyyy HH:mm" type="dateTime" required="false" title="Date Title" />
        <option title="Time Title" required="false" type="time" />

        <!-- Geospatial Fields -->

        <option title="Location Title" required="false" type="geometry" />
        <option title="Range Title" required="false" type="rangeBearing" />
        <option title="Route Title" required="false" type="route" />

        <!-- Numeric and Measurement Fields -->

        <option title="Number With Units Title" required="false" type="number" unitOptions="Unit" />
        <option title="Number Title" required="false" type="number" />

        <!-- Text Field -->

        <option title="Text Title" required="false" type="string" />

    </section>
</report>
```

### Adding Custom Templates to WinTAK

Custom WinTAK report templates can be added through the `Surveillance/Templates/` directory using either of the following methods:

**1. Add templates to `custom.xml`**

Add individual `<report>` definitions to the existing `custom.xml` file in the `Surveillance/Templates/` directory. Each report is defined using its own `<report>` element.

**2. Create a separate custom category**

Create a separate XML file in the `Surveillance/Templates/` directory. The filename identifies the custom category, while the XML contents define the individual report templates belonging to it.

Use a `<reports>` root element containing one or more `<report>` elements. Each `<report>` defines an individual template within that category.

For example, `Example.xml` creates a category containing two report templates:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<reports>
    <report type="First-Custom-Report">
        <section title="First Report" invert="False" role="All">
            <option title="Text Field" required="false" type="string" />
        </section>
    </report>

    <report type="Second-Custom-Report">
        <section title="Second Report" invert="False" role="All">
            <option title="Location" required="false" type="geometry" />
        </section>
    </report>
</reports>
```
Both methods allow custom report definitions to be loaded by WinTAK. Keep each report definition within its own `<report>` element and preserve the appropriate XML structure for the selected method.

Restart WinTAK after adding or modifying report definitions for the changes to take effect.

---

## Implementation Notes

- **Platform-specific XML:** ATAK and WinTAK use different report definition structures and attributes. Do not assume that a field or attribute supported by one implementation is supported by the other.
- **Field requirements:** The `required` attribute determines whether a field must be completed, where supported by the relevant platform.
- **Nested sections:** ATAK supports nested sections, including selectable sections represented by `<section id="checkbox">` inside a list. These can contain additional fields, lists, and nested sections.
- **Role-based sections:** The `role` attribute is used in report sections to distinguish portions intended for different roles, such as `All` and `Admin`. Its exact permission and visibility behavior should be verified in the target platform.
- **Selection controls:** Selection options and their behavior are configured differently between the two platforms. ATAK examples include checkbox, dropdown, radio, and nested selectable-section structures.
- **Geospatial inputs:** Geometry, range and bearing, route, and `rangeBearingLine` fields are demonstrated in ATAK examples. The `rangeBearingLine` configuration references source and destination geometry fields by their IDs.
- **Custom units and date/time attributes:** Replace example unit labels with those relevant to your reporting requirements. Additional attributes such as `unitOptions`, `constraint`, and `format` should be tested in the intended platform before relying on their behavior.
- **Report warnings:** ATAK report definitions can include a report-level `warning` attribute for additional instructions or handling notices.
- **Multiple reports:** A `<reports>` root element can contain multiple report definitions, as demonstrated in bundled ATAK examples.
- **Testing:** Validate modified templates in the intended platform before operational use. Field rendering, attribute behavior, and compatibility may vary between platform versions.
