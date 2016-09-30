## About the Scientrace BatchExploder
The **Scientrace BatchExploder** is an application which can be used in addition to **Scientrace XML**. **Scientrace XML** was designed to perform the ray trace simulation of a single setup per configuration file. The **Scientrace BatchExploder** allows the fast and easy construction of entire batches of configuration files, based on a template (a regular _Scientrace Configuration XML_ [**SCX**] file) and a _BatchExploder Configuration_ [**BEX**] file.

## Summary
The BEX file describes what variables in the SCX template should be replaced with what (series of) values. Each unique combination of variables should produce a separate new SCX file after running the BatchExploder with the BEX file as its parameter.

## Example:
```
<BatchConfig XMLSource="template.scx" ID="fonstra_explode" OutputDir="x" Key="@EXPLODED_KEY@%@REPLACED_KEY@%@SETKEY1@">

<Explode Key="EXPLODED_KEY" From="0" To="1" Step="1" PreDecimals="1" Decimals="1" />

<Replace Key="REPLACED_KEY" Value="value" />

<SubBatch Tag="a SubBatch Description">
  <ValueSet Tag="FirstSet">
    <Replace Key="SETKEY1" Value="alpha" />
    <Replace Key="SETKEY2" Value="one" />
  </ValueSet>
  <ValueSet Tag="SecondSet">
    <Replace Key="SETKEY1" Value="beta" />
    <Replace Key="SETKEY2" Value="two" />
  </ValueSet>
  <ValueSet Tag="ThirdSet">
    <Replace Key="SETKEY1" Value="gamma" />
    <Replace Key="SETKEY2" Value="three" />
  </ValueSet>
</SubBatch>

</BatchConfig>
```