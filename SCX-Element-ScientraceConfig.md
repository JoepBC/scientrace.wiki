The ScientraceConfig element is the [Root Element](http://en.wikipedia.org/wiki/Root_element) of the [[Scientrace Configuration XML]] File.

| Attribute | Value&nbsp;Class | Description | Mandatory |
|-----------|------------------|-------------|-----------|
| ConfigID | {[[SCX-Type String]]} | A description for the current config file and it's project-specific values. If not given Scientrace will use ConfigID = “unknown” as a default. | no
| TimeStamp | {[[SCX-Type String]]} | A user defined timestamp which is specific for the time at which the config file is created/rendered. If not given a ISO 8601 (or as C# calls it: “SortableDateTimePattern”) representation will be rendered by Scientrace at runtime, preceeded by “r_” (e.g. “r_2011-10-13T12:10:34'). | no
| PolarisationSupport | {[[SCX-Type Boolean]]} | A first order approach to simulate polarisation. Please study [[Scientrace Polarisation Support]] for more details. | def=true


| Attribute | Value&nbsp;Class | Description | Mandatory |
|-----------|------------------|-------------|-----------|
| PreProcess | [[SCX-Element PreProcess]] | Functions as a set of “constants” defined throughout the entire file. | no
| Output | [[SCX-Element Output]] | Output settings. What should Scientrace export? | yes
| ObjectEnvironment | [[SCX-Element ObjectEnvironment]] | The “3d-space” in which all objects are defined. | yes

## Example (BatchExploder Template)
~~~
<ScientraceConfig 
    PolarisationSupport="no" 
    ConfigID="@CONFIGKEY@" 
    ConfigDescription="@CONFIG_DESCRIPTION@"
    PolarisationSupport="yes">

--all configuration code here--

</ScientraceConfig>
~~~

## Example (after BatchExploder replacement)
~~~
<ScientraceConfig 
    PolarisationSupport="no" ConfigID="Orthogonal%3%0.30%25"
    ConfigDescription="@ORIENTATION@%@ROUGHNESS_ANGLE@%@ABSORPTION@%@INCIDENT_ANGLE@"
    PolarisationSupport="yes">

--all configuration code here--

</ScientraceConfig>
~~~
