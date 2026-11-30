## goal to convert Schematron to XSLT at build time

Maven plugin to convert Schematron (SCH) to XSLT at compile time using `ph-schematron-xslt` as the converter.

The conversion of Schematron to XSLT may be quite time consuming. That’s why this Maven plugin that does the conversion at build time to avoid perfoming the conversion every time.

By default the plugin is run in the Maven lifecycle phase *generate-resources*. The basic configuration of the plugin in the `pom.xml` looks like this (inside the `<build>/<plugins>` element), replacing `x.y.z` with the latest version number.

```xml
<plugin>
  <groupId>com.helger.maven</groupId>
  <artifactId>ph-schematron-maven-plugin</artifactId>
  <version>x.y.z</version>
  <executions>
    <execution>
      <goals>
        <goal>convert</goal>
      </goals>
    </execution>
  </executions>
</plugin>
```

The possible configuration parameters are:
* `schematronDirectory` - The directory where the Schematron files reside. Defaults to `${basedir}/src/main/schematron`.
* `schematronPattern` - A pattern for the Schematron files. Can contain Ant-style wildcards and double wildcards. All files that match the pattern will be converted. Files in the `schematronDirectory` and its subdirectories will be considered. Default is `**/*.sch`.
* `xsltDirectory` - The directory where the XSLT files will be saved. Default is `${basedir}/src/main/xslt`.
* `xsltExtension` - The file extension of the created XSLT files. Default is `.xslt`.
* `overwriteWithoutQuestion` - Overwrite existing Schematron files without notice? If this is set to `false` than existing XSLT files are not overwritten. Default is `true`.
* `phaseName` - Define the phase to be used for XSLT creation. By default the `defaultPhase` attribute of the Schematron file is used.
* `languageCode` - Define the language code for the XSLT creation. Default is `null` which means English. Supported language codes are: cs, de, en, fr, nl.
* `parameters` (since v5.0.2) - A map to provide custom parameter for the Schematron XSLTs (as in `allow-foreign`).

Example:

```xml
<configuration>
  ...
  <parameters> 
    <allow-foreign>true</allow-foreign>
    <anything>else</anything>
  </parameters>    
  ...
</configuration>
```
* `forceCacheResult` (since v.5.2.1) - Force the caching of results from SCH to XSLT.
* `xsltHeader` (since v6.2.2) - An optional header text that is added to all created XSLT files. The text will be added as an XML comment and can be multiline.
* `showProgress` (since v6.2.8) - If the transformation of a Schematron to XSLT takes longer than 5 seconds, a message is displayed every 5 seconds to inform you that the transformation is still in progress. This is enabled by default.
* `stopOnError` (since v6.3.2) - If an error occurs, shall the conversion stop or shall the next file be tried? For backwards compatibility reason, this is enabled by default.
* `schematronEngine` (since v9.1.1) - Select the Schematron to XSLT engine to use. Valid values are `iso-schematron`, `schxslt`, `schxslt-xslt1`, `schxslt2` and `pure-xslt` (with the aliases of the engines). The default value is `iso-schematron`.
* `xsltProcessor` (since v11.0.0) - The XSLT processor that runs the conversion: `saxon` or `phoxtrot` (see [[XSLT processors]]). The plugin contains Saxon. To use phoxtrot, add `ph-schematron-phoxtrot` as plugin dependency (see below) and set this parameter to `phoxtrot` - with two processors on the class path it must be set.

## goal to validate XML instances against Schematron rules

Maven plugin to validate XML files against convert Schematron (SCH) at compile time using [ph-schematron](https://github.com/phax/ph-schematron) as the validator.

This plugin was introduced in version 4.2.0.

By default the plugin is run in the Maven lifecycle phase *process-resources*. The basic configuration of the plugin in the `pom.xml` looks like this (inside the `<build>/<plugins>` element), replacing `x.y.z` with the latest version number:

```xml
<plugin>
  <groupId>com.helger.maven</groupId>
  <artifactId>ph-schematron-maven-plugin</artifactId>
  <version>x.y.z</version>
  <executions>
    <execution>
      <goals>
        <goal>validate</goal>
      </goals>
    </execution>
  </executions>
</plugin>
```

The possible configuration parameters are:
* `schematronFile` - The Schematron file to be applied. This parameter is mandatory.
* `schematronProcessingEngine` - The Schematron processing engine to be used: `pure-xpath` (alias `pure`), `pure-xslt` (alias `pure-saxon`), `iso-schematron` (aliases `iso`, `isoschematron`, `schematron`, `sch`), `schxslt` (aliases `schxslt1`, `schxslt-xslt2`), `schxslt-xslt1` (alias `schxslt1-xslt1`, since v11.1.0, for the query binding `xslt`), `schxslt2` or `xslt` (pre-compiled XSLT file). Default is `iso-schematron` since v6 (was previously `pure`).
* `xmlDirectory` - The directory where the XML files to be validated are contained. It is expected that the XML files in this directory match the Schematron rules. Either this parameter or `xmlErrorDirectory` parameter are mandatory.
* `xmlIncludes` - A pattern for the XML files to be included. Can contain Ant-style wildcards and double wildcards. All files that match the pattern will be validated. Files in the `xmlDirectory` and its subdirectories will be considered. Default is `**/*.xml`. Since v6.2.1 this is of type `String[]`, previously it was `String`.
* `xmlExcludes` - A pattern for the XML files to be excluded. Can contain Ant-style wildcards and double wildcards. All files that match the pattern will **NOT** be validated. Files in the `xmlDirectory` and its subdirectories will be considered. Since v6.2.1 this is of type `String[]`, previously it was `String`.
* `svrlDirectory` - The directory where the SVRL (Schematron Validation Report Language) files will be saved. If this property is not specified, no SVRL files will be written. By default the name of the SVRL file corresponds to the XML file that is validated (defined by the parameters `xmlDirectory`, `xmlIncludes` and `xmlExcludes`) with the suffix `.svrl`.
* `xmlErrorDirectory` (since v4.3.0) - The directory where the XML files to be validated are contained. It is expected that the XML files in this directory do **not** match the Schematron rules. Either this parameter or `xmlDirectory` parameter are mandatory.
* `xmlErrorIncludes` (since v4.3.0) - A pattern for the erroneous XML files to be included. Can contain Ant-style wildcards and double wildcards. All files that match the pattern will be validated. Files in the `xmlDirectory` and its subdirectories will be considered. Default is `**/*.xml`. Since v6.2.1 this is of type `String[]`, previously it was `String`.
* `xmlErrorExcludes` (since v4.3.0) - A pattern for the erroneous XML files to be excluded. Can contain Ant-style wildcards and double wildcards. All files that match the pattern will **NOT** be validated. Files in the `xmlDirectory` and its subdirectories will be considered. Since v6.2.1 this is of type `String[]`, previously it was `String`.
* `svrlErrorDirectory` (since v4.3.0) - The directory where the erroneous SVRL files will be saved. If this property is not specified, no SVRL files will be written. By default the name of the SVRL file corresponds to the XML file that is validated (defined by the parameters `xmlErrorDirectory`, `xmlErrorIncludes` and `xmlErrorExcludes`) with the suffix `.svrl`.
* `phaseName` - Define the phase to be used for XSLT creation. By default the `defaultPhase` attribute of the Schematron file is used.
* `languageCode` - Define the language code for the XSLT creation. Default is `null` which means English. Supported language codes are: cs, de, en, fr, nl.
* `parameters` (since v5.0.2) - Custom attributes to be used for the SCH to XSLT conversion. This parameter takes only effect with the `schematronProcessingEngine` `iso-schematron`, `schxslt`, `schxslt-xslt1`, `schxslt2` and `xslt`. By default no parameter is present.
* `failFast` (since v5.0.5) - If multiple XML files are validated this parameter defines whether the execution should fail at the first error (value `true`) or at the end only (value `false`). The default value is `true`.
* `forceCacheResult` (since v5.2.1) - Force the caching of results of the conversion from SCH to XSLT (the default is `false`)
* `lenient` (since v5.4.1) - If enabled, old deprecated Schematron namespace URIs can be read. This only has an effect when used with the `pure-xpath` engine (the default is `false`)
* `ignoreWarnings` (since v7.1.2) - If enabled, failed asserts and successful reports below level error (warnings and information) are neither logged nor counted (the default is `false`). Since v11.0.0 they don't make the validation fail anyway, unless `failOnValidationWarn` or `failOnValidationInfo` is set.
* `xsltProcessor` (since v11.0.0) - The XSLT processor for the engines `iso-schematron`, `schxslt`, `schxslt-xslt1`, `schxslt2` and `xslt`: `saxon` or `phoxtrot` (see [[XSLT processors]]). Same rules as for the `convert` goal.
* `failOnValidationError` (since v11.0.0) - If enabled, an XML file with at least one Schematron error fails, also if it is in `xmlErrorDirectory` (the default is `false`).
* `failOnValidationWarn` (since v11.0.0) - If enabled, an XML file with at least one Schematron warning fails (the default is `false`).
* `failOnValidationInfo` (since v11.0.0) - If enabled, an XML file with at least one Schematron information fails (the default is `false`).
* `errorRoles` (since v11.0.0) - A list of values of the `role`, `flag` or `severity` attributes that are treated as error (case insensitive), e.g. to make `warning` fail the build. By default none is present.
* `catalogFiles` (since v11.0.0) - A list of OASIS XML catalog files (read with the JDK catalog API) used to resolve entities and URIs of the Schematron and of the XML files. With a catalog, each XML file is read into a DOM with the catalog before it is validated: external DTDs and entities are loaded only via the catalog, and a DTD or entity that is not in the catalog makes the file fail (it is not loaded from its system ID). By default none is present.

Which failed asserts and successful reports make an XML file fail (since v11.0.0):
* The level of a failed assert or successful report comes from its `severity`, `flag` or `role` attribute (in this order): `info`, `information`, `hint` etc. are information, `warn` and `warning` are warnings, `fatal` is a fatal error, and every other or missing value is an error. Values listed in `errorRoles` are errors.
* A file in `xmlDirectory` fails if it has at least one error or fatal error. A file in `xmlErrorDirectory` fails if it has none.
* Warnings and information are logged, but make a file fail only with `failOnValidationWarn` or `failOnValidationInfo`. Before v11.0.0 every failed assert and successful report made a file in `xmlDirectory` fail, unless `ignoreWarnings` was set.

Example:

```xml
<configuration>
  <schematronFile>${basedir}/src/main/schematron/rules.sch</schematronFile>
  <xmlDirectory>${basedir}/src/test/resources/valid</xmlDirectory>
  <failOnValidationWarn>true</failOnValidationWarn>
  <errorRoles>
    <errorRole>fatal</errorRole>
  </errorRoles>
  <catalogFiles>
    <catalogFile>${basedir}/src/main/catalog/catalog.xml</catalogFile>
  </catalogFiles>
</configuration>
```

### Using phoxtrot in the Maven plugin (since v11.0.0)

Add `ph-schematron-phoxtrot` as dependency of the plugin and select it, replacing `x.y.z` with the latest version number:

```xml
<plugin>
  <groupId>com.helger.maven</groupId>
  <artifactId>ph-schematron-maven-plugin</artifactId>
  <version>x.y.z</version>
  <dependencies>
    <dependency>
      <groupId>com.helger.schematron</groupId>
      <artifactId>ph-schematron-phoxtrot</artifactId>
      <version>x.y.z</version>
    </dependency>
  </dependencies>
  <configuration>
    <xsltProcessor>phoxtrot</xsltProcessor>
    ...
  </configuration>
</plugin>
```

## goal to preprocess Schematron files

Maven plugin to preprocess a Schematron file and write the resulting file to disk.

This plugin was introduced in version 5.0.9.

By default the plugin is run in the Maven lifecycle phase *generate-resources*. The basic configuration of the plugin in the `pom.xml` looks like this (inside the `<build>/<plugins>` element), replacing `x.y.z` with the latest version number:

```xml
<plugin>
  <groupId>com.helger.maven</groupId>
  <artifactId>ph-schematron-maven-plugin</artifactId>
  <version>x.y.z</version>
  <executions>
    <execution>
      <goals>
        <goal>preprocess</goal>
      </goals>
    </execution>
  </executions>
</plugin>
```

The possible configuration parameters are:
* `sourceFile` - The source Schematron file to be preprocessed. This parameter is mandatory.
* `targetFile` - The target (preprocessed) Schematron file to be written. This parameter is mandatory.
* `overwriteWithoutNotice` - Overwrite existing Schematron files without notice? If this is set to `false` than existing Schematron files are not overwritten (before v11.0.0 they were overwritten anyway). The default value is `true`.
* `keepTitles` - If this is set to `false` than `<title>` elements will be removed. The default value is `false`.
* `keepDiagnostics` - If this is set to `false` than `<diagnostic>` elements will be removed. The default value is `false`.
* `keepReports` - Should `<report>` elements be kept or should they be converted to `<assert>` elements? The default value is `false`.
* `keepEmptyPatterns` - Should `<pattern>` elements without a single rule be kept or deleted? The default value is `false`.
* `schHeader` (since v6.2.2) - An optional header text that is added to all created SCH files. The text will be added as an XML comment and can be multiline.

The Schematron is preprocessed with its own query binding. The result is written indented, with the Schematron namespace as default namespace and the prefixes `xsl`, `svrl` and those of all `ns` elements. Elements that don't match the Schematron version are logged. The Ant task `schematron-preprocess` works the same way since v11.0.0 (see [[ANT tasks]]).

## goal to report the streamability of a Schematron (since v11.0.0)

Maven plugin goal to report per rule whether a Schematron can be validated while streaming the instance document (`motionless`, `burst` or `non-local`), and to optionally fail the build if the Schematron needs more than a maximum class.
See [[Streamability]] for what the classes mean and what is analysed.

By default the plugin is run in the Maven lifecycle phase *process-resources*. The basic configuration of the plugin in the `pom.xml` looks like this (inside the `<build>/<plugins>` element), replacing `x.y.z` with the latest version number:

```xml
<plugin>
  <groupId>com.helger.maven</groupId>
  <artifactId>ph-schematron-maven-plugin</artifactId>
  <version>x.y.z</version>
  <executions>
    <execution>
      <goals>
        <goal>streamability</goal>
      </goals>
    </execution>
  </executions>
  <configuration>
    <schematronFile>${basedir}/src/main/schematron/rules.sch</schematronFile>
    <maximumClass>burst</maximumClass>
  </configuration>
</plugin>
```

The possible configuration parameters are:
* `schematronFile` - The Schematron file to be analysed. This parameter is mandatory.
* `maximumClass` - The worst streamability class the Schematron may have: `motionless`, `burst` or `non-local`. If the Schematron needs more, the build fails. If it is not set, the report is only logged.

The summary and every expression that is not motionless are logged with level *info*.
