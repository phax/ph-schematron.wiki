# Welcome to the ph-schematron wiki

ph-schematron is a Java library that validates XML documents via [ISO Schematron](http://www.schematron.com).

Schematron is an XML based validation language to validate XML documents.

Schematron is part of the ISO 19757 standard "Information technology — Document Schema Definition Languages (DSDL)", Part 3 "Rule-based validation — Schematron".
Until version 2016 the standard was free, since the 2020 version the standard needs to be bought.

This Wiki should provide you with all the information you need for version 6 and later releases. See the menu on the right side for your sub-navigation.

The following table shows the different Schematron implementations supported by ph-schematron:

| Schematron implementation | Rule representation | Module | Handler Class | XSLT processor | Comment |
| ------------------------- | ------------------- | ------ | ------------- | -------------- | ------- |
| ISO Schematron | SCH  | ph-schematron-isosch   | `SchematronResourceSCH`           | Saxon or phoxtrot | The SCH is converted to XSLT with the ISO Schematron XSLTs on first use; the result is cached |
| SchXslt        | SCH  | ph-schematron-schxslt  | `SchematronResourceSchXslt_XSLT2` | Saxon or phoxtrot | The SCH is converted to XSLT with SchXslt 1 on first use; the result is cached |
| SchXslt (XSLT 1) | SCH | ph-schematron-schxslt | `SchematronResourceSchXslt_XSLT1` | Saxon or phoxtrot | Since v11.1.0. The SCH with the `xslt` query binding (or none) is converted to XSLT 1.0 with SchXslt 1 on first use; the result is cached |
| SchXslt2       | SCH  | ph-schematron-schxslt2 | `SchematronResourceSchXslt2`      | Saxon or phoxtrot | The SCH is converted to XSLT with SchXslt 2 on first use; the result is cached |
| Prebuilt XSLT  | XSLT | ph-schematron-xslt     | `SchematronResourceXSLT`          | Saxon or phoxtrot | Applies an XSLT that was created before (e.g. at build time) - no conversion at runtime |
| Pure XPath     | SCH  | ph-schematron-pure     | `SchematronResourcePureXPath`     | - (uses Saxon XPath) | Java implementation, limited to XPath expressions. Can *not* handle XSLT content. `SchematronResourcePure` is its deprecated pre-v10 name |
| Pure XSLT      | SCH  | ph-schematron-pure-xslt | `SchematronResourcePureXslt`     | Saxon or phoxtrot | Creates the XSLT in Java (without the ISO Schematron XSLTs) and runs it on the selected XSLT processor (since v11.1.0; before on Saxon only); supports XSLT content such as `xsl:function` |

The modules `ph-schematron-isosch`, `ph-schematron-schxslt`, `ph-schematron-schxslt2` and `ph-schematron-xslt` (since v11.0.0) and `ph-schematron-pure-xslt` (since v11.1.0) need an XSLT processor module as an additional dependency, see [[XSLT processors]].
See [[Usage]] for how to validate XML documents with them.

Using the [[Maven plugin]] is a good way to convert the SCH files to XSLT files at build time.
Since v11.0.0 the same functionality is available as [[Command line client]].

## Project modules

The project module structure was heavily reworked for version 6 to be more modular and flexible.

### ph-schematron-api

This module contains the basic shared components used by the different implementation modules (see below).
This module is always required.

It transitively depends on [ph-commons, ph-xml, ph-jaxb](https://github.com/phax/ph-commons) and [SLF4J](http://www.slf4j.org/).
Since v10.2 it no longer depends on [Saxon HE](http://saxon.sourceforge.net/) - that moved to `ph-schematron-saxon` (see below).

### ph-schematron-saxon

This module contains the Saxon specific parts shared by the implementation modules - among them `SchematronTransformerFactory`, `SchematronProcessorFactory` and `SaxonDOMSource`.
It was extracted from `ph-schematron-api` in v10.2, so that a consumer that only reads validation results does not need [Saxon HE](http://saxon.sourceforge.net/).

Since v11.0.0 it is one of the two XSLT processors (see [[XSLT processors]]): the XSLT based modules (`ph-schematron-isosch`, `ph-schematron-xslt`, `ph-schematron-schxslt`, `ph-schematron-schxslt2`) no longer depend on it, so it must be declared explicitly to use them with Saxon.
`ph-schematron-pure` still depends on it; `ph-schematron-pure-xslt` did so up to v11.0.x.

```xml
<dependency>
  <groupId>com.helger.schematron</groupId>
  <artifactId>ph-schematron-saxon</artifactId>
  <version>x.y.z</version>
</dependency>
```

### ph-schematron-phoxtrot

Since v11.0.0 this module contains the XSLT processor phoxtrot, a Java XPath 3.1 / XSLT 3.0 processor, as an alternative to Saxon for the XSLT based modules.
See [[XSLT processors]] for its settings and the known differences to Saxon.

```xml
<dependency>
  <groupId>com.helger.schematron</groupId>
  <artifactId>ph-schematron-phoxtrot</artifactId>
  <version>x.y.z</version>
</dependency>
```

### ph-schematron-isosch

This module uses the original XSLTs provided by the https://github.com/schematron/schematron project to convert SCH to XSLT (`SchematronResourceSCH`).

The dependency for `ph-schematron-isosch` looks like this, replacing `x.y.z` with the latest version number:

```xml
<dependency>
  <groupId>com.helger.schematron</groupId>
  <artifactId>ph-schematron-isosch</artifactId>
  <version>x.y.z</version>
</dependency>
```

### ph-schematron-xslt

This module applies XSLTs that were created from a Schematron before, e.g. with the [[Maven plugin]] (`SchematronResourceXSLT`).

The dependency for `ph-schematron-xslt` looks like this, replacing `x.y.z` with the latest version number:

```xml
<dependency>
  <groupId>com.helger.schematron</groupId>
  <artifactId>ph-schematron-xslt</artifactId>
  <version>x.y.z</version>
</dependency>
```

### ph-schematron-schxslt

This module uses the XSLTs provided by the https://github.com/schxslt/schxslt project.
This module was added for the v6 major release and might need additional tweeking, especially in the direction of parameters and configurability.

It contains two engines:
* `SchematronResourceSchXslt_XSLT2` (engine `schxslt`) for Schematrons with the query binding `xslt2` or `xslt3` - the created XSLT is an XSLT 2.0 or 3.0.
* `SchematronResourceSchXslt_XSLT1` (engine `schxslt-xslt1`, since v11.1.0) for Schematrons with the query binding `xslt` or without a query binding - the created XSLT is an XSLT 1.0, that both XSLT processors run in backwards compatible mode. Other query bindings are rejected.

The dependency for `ph-schematron-schxslt` looks like this, replacing `x.y.z` with the latest version number:

```xml
<dependency>
  <groupId>com.helger.schematron</groupId>
  <artifactId>ph-schematron-schxslt</artifactId>
  <version>x.y.z</version>
</dependency>
```

### ph-schematron-schxslt2

This module uses the XSLTs of SchXslt 2 (https://codeberg.org/SchXslt/schxslt2) to convert SCH to XSLT (`SchematronResourceSchXslt2`).

The dependency for `ph-schematron-schxslt2` looks like this, replacing `x.y.z` with the latest version number:

```xml
<dependency>
  <groupId>com.helger.schematron</groupId>
  <artifactId>ph-schematron-schxslt2</artifactId>
  <version>x.y.z</version>
</dependency>
```

### ph-schematron-pure

Alternatively `ph-schematron-pure` offers a Java-native implementation for the Schematron XPath binding which offers superior performance over the XSLT approach but can only be used, if the Schematron rules consist purely of XPath expressions and don't contain any XSLT.

The dependency for `ph-schematron-pure` looks like this, replacing `x.y.z` with the latest version number:

```xml
<dependency>
  <groupId>com.helger.schematron</groupId>
  <artifactId>ph-schematron-pure</artifactId>
  <version>x.y.z</version>
</dependency>
```

Note: up to and including v5.x the Maven groupId was `com.helger`.

### ph-schematron-pure-xslt

This module creates an XSLT from the Schematron in Java, without the ISO Schematron XSLTs, and runs it on the selected XSLT processor (`SchematronResourcePureXslt`).
Since v11.1.0 it depends on no XSLT processor: add `ph-schematron-saxon` or `ph-schematron-phoxtrot` as well, see [[XSLT processors]].
Unlike `ph-schematron-pure` it supports Schematrons with XSLT content such as `xsl:function`.

The dependency for `ph-schematron-pure-xslt` looks like this, replacing `x.y.z` with the latest version number:

```xml
<dependency>
  <groupId>com.helger.schematron</groupId>
  <artifactId>ph-schematron-pure-xslt</artifactId>
  <version>x.y.z</version>
</dependency>
```

### ph-schematron-streamability

Reports per rule whether a Schematron can be validated while streaming the instance document (since v11.0.0).
It works for every engine and needs no XSLT processor. See [[Streamability]] for details.

Add the following to your pom.xml to use this artifact, replacing `x.y.z` with the latest version number:

```xml
<dependency>
  <groupId>com.helger.schematron</groupId>
  <artifactId>ph-schematron-streamability</artifactId>
  <version>x.y.z</version>
</dependency>
```

### ph-schematron-validator

It is a validator for Schematron definitions based on RelaxNG definition. This is NOT for validation XML documents against Schematron rules.

Add the following to your pom.xml to use this artifact, replacing `x.y.z` with the latest version number:

```xml
<dependency>
  <groupId>com.helger.schematron</groupId>
  <artifactId>ph-schematron-validator</artifactId>
  <version>x.y.z</version>
</dependency>
```

### ph-schematron-engine-factory

Since v11.0.0 this module contains the logic that the [[Maven plugin]], the [[ANT tasks]] and the [[Command line client]] share: creating the resource of every Schematron engine (`SchematronEngineFactory` with `SchematronEngineSettings`), validating XML files against an expectation (`SchematronValidationRunner`), converting Schematron files to XSLT (`SchematronXsltCreator`), preprocessing (`SchematronFilePreprocessor`) and reading XML catalogs (`SchematronCatalogHelper`).
It depends on all engine modules, but not on an XSLT processor.

```xml
<dependency>
  <groupId>com.helger.schematron</groupId>
  <artifactId>ph-schematron-engine-factory</artifactId>
  <version>x.y.z</version>
</dependency>
```

Since v11.1.0 `SchematronXsltCreator` also converts a Schematron to XSLT in memory, with the same code for every engine that creates an XSLT (`iso-schematron`, `schxslt`, `schxslt2`, `pure-xslt`):

```java
final SchematronEngineSettings aSettings = new SchematronEngineSettings ().setEngine (ESchematronEngine.SCHXSLT2);
final String sXslt = new SchematronXsltCreator (aSettings, aLogHandler).createXsltString (new ReadableResourceByteArray (aSchBytes),
                                                                                         null);
```

`createXsltDocument` returns the DOM `Document` instead.

### ph-schematron-cli

Since v11.0.0 this module contains the [[Command line client]]. Its executable JAR `ph-schematron-cli-x.y.z-shaded.jar` contains all dependencies.
