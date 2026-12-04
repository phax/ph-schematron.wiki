Since ph-schematron 4.3.0 there is an [Apache ANT](https://ant.apache.org/) task that enables you to validate XML files against Schematron rules.
As I'm not an Ant expert please forgive me if some of the explanations are not 100% accurate.
ph-schematron 5.0.0 adds a new task for preprocessing Schematron files. 
ph-schematron 11.0.0 adds tasks for the streamability report and for converting Schematron files to XSLT.
Since 11.0.0 the Ant tasks and the [[Maven plugin]] share the same implementation and offer the same functionality.

## Validate documents with Schematron (since 4.3.0)

### Declare the task

There is currently only one task:

```xml
<taskdef name="schematron" classname="com.helger.schematron.ant.Schematron" />
```

For this Ant Task to be available you need to include the `ph-schematron-ant-task` "JAR with dependencies" in your classpath.
Alternatively you can use the `classpath` attribute to reference a classpath that is defined internally in the build script.

A compiled version of the "JAR with dependencies" is [available at the Maven Central Repository](https://repo1.maven.org/maven2/com/helger/ph-schematron-ant-task/).

### Execute task

The validation itself looks like this:

```xml
  <target name="validate">
...
    <schematron schematronFile="sample_schematron.sch" expectSuccess="true">
      <fileset dir="xml">
        <include name="*.xml" />
        <exclude name="err*.xml" />
      </fileset>
    </schematron>
...
  </target>
```

Basically you declare the Schematron file (relative to the project's base directory),
define whether you expect a successful validation or failures,
and finally you name the XML files to be validated (as resource collections - e.g. Filesets).

The `schematron` element allows for the following attributes:
  * `File` **schematronFile** - The Schematron file to be used for validation
  * `String` **schematronProcessingEngine** - The internal engine to be used. Since v10.0.0 the following engines are supported (canonical id, with the accepted aliases in parentheses):
    * `pure-xpath` (alias `pure`) - the pure-Java XPath-only engine.
    * `pure-xslt` (alias `pure-saxon`) - the pure-Java engine that generates an XSLT stylesheet (XSLT 3.0 unless `xsltVersion` is set) and runs it on the selected XSLT processor (before v11.1.0 via Saxon only). Added in v10.0.0.
    * `iso-schematron` (aliases `iso`, `isoschematron`, `schematron`, `sch`) - the SCH file is converted to XSLT via the ISO Schematron stylesheet chain and applied from there. **This is the default.**
    * `schxslt` (aliases `schxslt1`, `schxslt-xslt2`) - the SchXslt v1 engine (XSLT 2). Added to the Ant task in v10.0.0.
    * `schxslt-xslt1` (alias `schxslt1-xslt1`) - the SchXslt v1 engine (XSLT 1) for Schematrons with the query binding `xslt` or without a query binding. Added in v11.1.0.
    * `schxslt2` - the SchXslt v2 engine (XSLT 3). Added to the Ant task in v10.0.0.
    * `xslt` - apply a pre-built XSLT file directly.
    
    All engine ids that existed before v10 (`pure`, `schematron`, `sch`, `xslt`) continue to work as aliases, so existing build scripts need no change. Note: prior to v10.0.0 the Ant task only supported `pure`, `schematron` and `xslt`.
  * `String` **xsltProcessor** (since v11.0.0) - The XSLT processor for the engines `pure-xslt`, `iso-schematron`, `schxslt`, `schxslt-xslt1`, `schxslt2` and `xslt`: `saxon` or `phoxtrot` (see [[XSLT processors]]). If not set, the only XSLT processor on the class path is used; with both on the class path it must be set.
  * `String` **xsltVersion** (since v11.2.0) - The XSLT version: `1.0`, `2.0` or `3.0`. For the engine `pure-xslt` the version of the generated XSLT (default `3.0`). For the engine `xslt` the version the XSLT is written for: the XSLT processor must support at least this version, and the XSLT must declare this or a lower version (default: no check). Ignored by the other engines.
  * `File` **svrlDirectory** - An optional directory where the SVRL files should be written to.
  * `String` **phaseName** - The optional Schematron phase to be used. Available for all engines except `xslt` (for a pre-built `xslt` the phase was already fixed when the XSLT was created).
  * `String` **languageCode** - The optional language code to be used. Only used by the XSLT-generating engines `iso-schematron`, `schxslt`, `schxslt-xslt1` and `schxslt2`. It has no effect for the `pure-xpath` / `pure-xslt` engines or for a pre-built `xslt` (there it was defined when the XSLT was created). Default is English (en). Supported language codes are: cs, de, en, fr, nl.
  * `boolean` **expectSuccess** - `true` to expect successful validation, `false` to expect validation errors. If the expectation is incorrect, the build will fail.
  * `boolean` **failOnError** (since v5.0.0) - `true` to break the build if an error occurred, `false` to continue with the following tasks on error. The default value is `true`.
  * `boolean` **failOnValidationError** (since v5.0.11) - `true` to break the build, if any Schematron error is reported, also with `expectSuccess="false"` and independent of `failOnError`. The default value is `false`.
  * `boolean` **failOnValidationWarn** (since v5.0.11) - `true` to break the build, if any Schematron warning is reported, independent of `failOnError`. The default value is `false`.
  * `boolean` **failOnValidationInfo** (since v5.0.11) - `true` to break the build, if any Schematron information is reported, independent of `failOnError`. The default value is `false`.
  * `boolean` **lenient** (since v11.0.0) - `true` to read old deprecated Schematron namespace URIs. Only used by the `pure-xpath` engine. The default value is `false`.
  * `boolean` **ignoreWarnings** (since v11.0.0) - `true` to neither log nor count failed asserts and successful reports below level error (warnings and information). The default value is `false`.
  * `boolean` **failFast** (since v11.0.0) - `true` to stop at the first XML file that does not meet `expectSuccess`, `false` to validate all files and report all failures at the end. The default value is `true`.

Only failed asserts and successful reports with level error or fatal error decide whether `expectSuccess` is met.
The level comes from the `severity`, `flag` or `role` attribute (in this order): `info`, `information`, `hint` etc. are information, `warn` and `warning` are warnings, `fatal` is a fatal error, and every other or missing value is an error.
Warnings and information are logged, and break the build only with `failOnValidationWarn` or `failOnValidationInfo`.

The following child elements are allowed:
* `<errorRole>` (since v5.0.2)
    * The usage of the element is optional.
    * The `role` attribute allows to define values of `role` and `flag` attributes in Schematrons that are considered as errors.
    * If this element is combined with the `failOnError` attribute you can break the build if an assertion with the respective `role` or `flag` fails.
    * Since v11.0.0 the roles apply to this task only; the global error level determinator of `SVRLHelper` is no longer changed.
* `<parameter>` (since v5.0.6)
    * The usage of the element is optional.
    * The element is only interpreted for the XSLT-based engines: `iso-schematron` (`sch`), `schxslt`, `schxslt-xslt1`, `schxslt2` and `xslt`. It is ignored by the `pure-xpath` / `pure-xslt` engines.
    * The attribute 'name' defines the custom attribute name.
    * The attribute 'value' defines the custom attribute value. If the value is omitted, an empty String is passed instead. 
  
Additionally you can use an `XMLCatalog` that acts as an Entity and URI resolver both for the Schematron and the XML files to be validated! See https://ant.apache.org/manual/Types/xmlcatalog.html for details on the XML catalog.
Since v11.0.0 the XML files are read with the catalog for all engines (previously only for `pure-xpath`): external DTDs and entities are loaded only via the catalog, and a DTD or entity that is not in the catalog makes the file fail (it is not loaded from its system ID).
Here is an example that shows how to use an inline XML catalog:

```xml
  <target name="validate">
    <schematron schematronFile="../sch/test.sch" 
                expectSuccess="true"
                schematronProcessingEngine="pure">
      <fileset dir=".">
        <include name="test.xml" />
      </fileset>
      <xmlcatalog>
        <dtd publicId="-//bla//DTD XML test//EN" location="../dtd/test.dtd"/>
      </xmlcatalog>
      <errorRole role="fatal" />
      <parameter name="allow-foreign" value="true" />
    </schematron>
  </target>
```


## Preprocess a Schematron file (since 5.0.0)

### Declare the task

There is currently only one task:

```xml
<taskdef name="schematron-preprocess" classname="com.helger.schematron.ant.SchematronPreprocess" />
```

For this Ant Task to be available you need to include the `ph-schematron-ant-task` "JAR with dependencies" in your classpath.
Alternatively you can use the `classpath` attribute to reference a classpath that is defined internally in the build script.

### Execute task

The validation itself looks like this:

```xml
  <target name="validate">
...
    <schematron-preprocess srcFile="src.sch" dstFile="dst.sch" />
...
  </target>
```

Basically you define source and destination Schematron files and that's it.
Additionally you can define a few settings controlling the output.

The `schematron-preprocess` element allows for the following attributes:
  * `File` **srcFile** - The source Schematron file to be preprocessed. This parameter is required.
  * `File` **dstFile** - The destination file in which the preprocessed content should be written. This parameter is required.
  * `boolean` **keepTitles** - `true` to keep `<title>`-elements, `false` to delete them. Default is `false`.
  * `boolean` **keepDiagnostics** - `true` to keep `<diagnostic>`-elements, `false` to delete them. Default is `false`.
  * `boolean` **keepReports** - `true` to keep `<report>`-elements, `false` to change them to `<assert>`-elements. Default is `false`.
  * `boolean` **keepEmptyPatterns** - `true` to keep `<pattern>`-elements without rules, `false` to delete them. Default is `false` since v11.0.0 (previously `true`).
  * `String` **schHeader** (since v11.0.0) - An optional header text that is added as an XML comment. It can be multiline.
  * `boolean` **overwriteWithoutNotice** (since v11.0.0) - `false` to leave an existing destination file untouched. Default is `true`.
  * `boolean` **failOnError** - `true` to break the build if an error occurred, `false` to continue with the following tasks on error.

Since v11.0.0 the task works like the Maven goal `preprocess`: the Schematron is preprocessed with its own query binding (previously always XPath), also if it is already preprocessed.
The result is written indented, with the Schematron namespace as default namespace and the prefixes `xsl`, `svrl` and those of all `ns` elements.
Elements that don't match the Schematron version are logged.

## Convert Schematron files to XSLT (since 11.0.0)

Converts Schematron files to XSLT files, like the `convert` goal of the [[Maven plugin]].
The created XSLT files can be used with the engine `xslt` of the `schematron` task.

### Declare the task

```xml
<taskdef name="schematron-convert" classname="com.helger.schematron.ant.SchematronConvert" />
```

For this Ant Task to be available you need to include the `ph-schematron-ant-task` "JAR with dependencies" in your classpath.

### Execute task

```xml
  <target name="convert">
    <schematron-convert schematronDirectory="src/main/schematron" xsltDirectory="build/xslt" xsltHeader="Version 1.0">
      <parameter name="allow-foreign" value="true" />
    </schematron-convert>
  </target>
```

The `schematron-convert` element allows for the following attributes:
  * `File` **schematronDirectory** - The directory where the Schematron files reside. This parameter is required.
  * `String` **schematronPattern** - A pattern for the Schematron files, with Ant-style wildcards and double wildcards. Files in the `schematronDirectory` and its subdirectories are considered. Default is `**/*.sch`.
  * `File` **xsltDirectory** - The directory where the XSLT files are written, with the relative path of the Schematron file. This parameter is required.
  * `String` **xsltExtension** - The file extension of the created XSLT files. Default is `.xslt`.
  * `boolean` **overwriteWithoutQuestion** - `false` to leave existing XSLT files untouched. Default is `true`.
  * `String` **schematronEngine** - The engine that creates the XSLT: `iso-schematron`, `schxslt`, `schxslt-xslt1`, `schxslt2` or `pure-xslt` (with the aliases of the engines). Default is `iso-schematron`.
  * `String` **xsltProcessor** - The XSLT processor for the engines `pure-xslt`, `iso-schematron`, `schxslt`, `schxslt-xslt1` and `schxslt2`: `saxon` or `phoxtrot` (see [[XSLT processors]]). If not set, the only XSLT processor on the class path is used.
  * `String` **xsltVersion** (since v11.2.0) - The XSLT version of the XSLT generated by the engine `pure-xslt`: `1.0`, `2.0` or `3.0` (the default). Ignored by the other engines.
  * `String` **phaseName** - The optional Schematron phase to be used. By default the `defaultPhase` attribute of the Schematron is used.
  * `String` **languageCode** - The optional language code to be used. Only used by the engines `iso-schematron`, `schxslt`, `schxslt-xslt1` and `schxslt2`. Supported language codes are: cs, de, en, fr, nl.
  * `boolean` **forceCacheResult** - `true` to force the caching of the SCH to XSLT conversion. Default is `false`.
  * `String` **xsltHeader** - An optional header text that is added to all created XSLT files as an XML comment. It can be multiline.
  * `boolean` **showProgress** - `true` to log a message every 5 seconds while a conversion takes longer. Default is `true`.
  * `boolean` **stopOnError** - `true` to stop at the first Schematron file that cannot be converted, `false` to continue with the next file. Default is `true`.
  * `boolean` **failOnError** - `true` to break the build if an error occurred, `false` to continue with the following tasks on error.

The nested `<parameter>` element (attributes `name` and `value`) works like in the `schematron` task. It is ignored by the engine `pure-xslt`.

## Report the streamability of a Schematron (since 11.0.0)

Reports per rule whether a Schematron can be validated while streaming the instance document (`motionless`, `burst` or `non-local`), and optionally fails if the Schematron needs more than a maximum class.
See [[Streamability]] for what the classes mean and what is analysed.

### Declare the task

```xml
<taskdef name="schematron-streamability" classname="com.helger.schematron.ant.SchematronStreamability" />
```

For this Ant Task to be available you need to include the `ph-schematron-ant-task` "JAR with dependencies" in your classpath.

### Execute task

```xml
  <target name="streamability">
    <schematron-streamability schematronFile="rules.sch" maximumClass="burst" />
  </target>
```

The `schematron-streamability` element allows for the following attributes:
  * `File` **schematronFile** - The Schematron file to be analysed. This parameter is required.
  * `String` **maximumClass** - The worst streamability class the Schematron may have: `motionless`, `burst` or `non-local`. If the Schematron needs more, the task fails. If it is not set, the report is only logged.
  * `boolean` **failOnError** - `true` to break the build if an error occurred (including a Schematron that needs more than `maximumClass`), `false` to continue with the following tasks on error.
