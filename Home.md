# Welcome to the ph-schematron wiki

ph-schematron is a Java library that validates XML documents via [ISO Schematron](http://www.schematron.com).

Schematron is an XML based validation language to validate XML documents.

Schematron is part of the ISO 19757 standard "Information technology — Document Schema Definition Languages (DSDL)", Part 3 "Rule-based validation — Schematron".
Until version 2016 the standard was free, since the 2020 version the standard needs to be bought.

This Wiki should provide you with all the information you need for version 6 and later releases. See the menu on the right side for your sub-navigation.

The following table shows the different Schematron implementations supported by ph-schematron:

| Schematron implementation | Rule representation | Module | Handler Class | Comment |
| ------------------------- | ------------------- | ------ | ------------- | ------- |
| ISO Schematron | SCH  | ph-schematron-xslt    | `SchematronResourceSCH`           | Inefficient, as the SCH is converted to XSLT all the time | 
| ISO Schematron | XSLT | ph-schematron-xslt    | `SchematronResourceXSLT`          |  | 
| SchXslt        | SCH  | ph-schematron-schxslt | `SchematronResourceSchXslt_XSLT2` | Inefficient, as the SCH is converted to XSLT all the time. After conversion use `SchematronResourceXSLT` | 
| Pure           | SCH  | ph-schematron-pure    | `SchematronResourcePure`          | Is limited to XPath expressions. Can *not* handle XSLT expressions | 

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
The pure modules (`ph-schematron-pure`, `ph-schematron-pure-xslt`) still depend on it.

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

### ph-schematron-xslt

This module uses the original XSLTs provided by the https://github.com/schematron/schematron project.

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

The dependency for `ph-schematron-schxslt` looks like this, replacing `x.y.z` with the latest version number:

```xml
<dependency>
  <groupId>com.helger.schematron</groupId>
  <artifactId>ph-schematron-schxslt</artifactId>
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

### ph-schematron-cli

Since v11.0.0 this module contains the [[Command line client]]. Its executable JAR `ph-schematron-cli-x.y.z-shaded.jar` contains all dependencies.
