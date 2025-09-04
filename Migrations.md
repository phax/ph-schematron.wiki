This page lists known traps and pit falls when migrating from one version to another.
It is highly recommended to only perform a step of one major version, and not skip a major version.

## v8 &rarr; v9

* The minimum Java version changed from Java 11 to Java 17

## v6 &rarr; v7

* Using Java 11 as the baseline
* Updated to ph-commons 11
* Using JAXB 4.0 as the baseline

## v5 &rarr; v6

* The Maven group ID changed from `com.helger` to `com.helger.schematron`
* In this version the submodule structure was modified
    * `ph-schematron` was split in `ph-schematron-api`, `ph-schematron-pure` and `ph-schematron-xslt` - you need to choose a different artifact
    * You need to pick either `ph-schematron-pure` or `ph-schematron-xslt` depending on the engine you want to use
    * Alternatively you can use the new `ph-schematron-schxslt` module
    * Note: the Maven Plugin and the ANT task support all engines
* Some classes moved to different packages (e.g. `SchematronResourceSCH` was moved from `com.helger.schematron.xslt` to `com.helger.schematron.sch`)
