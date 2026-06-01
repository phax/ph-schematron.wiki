This page lists known traps and pit falls when migrating from one version to another.
It is highly recommended to only perform a step of one major version, and not skip a major version.

## v9.2 &rarr; v10.0

v10 introduces two new Maven modules. The split is a pure restructuring: existing behaviour is unchanged, but consumers who use the affected classes must update their Maven coordinates and, for the model layer, their Java imports.

### Engine naming: pure-xpath / pure-xslt

The two pure-Java engines are now consistently named `pure-xpath` (the XPath-only engine, previously just "pure") and `pure-xslt` (the new in-v10 Saxon-native engine that emits XSLT 3.0 in Java and runs it through Saxon `s9api`). Concretely:

| v9.2 / pre-rename | v10.0 canonical |
|---|---|
| Class `com.helger.schematron.pure.SchematronResourcePure` | Same class, now `@Deprecated(since="10.0.0", forRemoval=false)`. The new canonical name is `com.helger.schematron.pure.SchematronResourcePureXPath`, which is a thin source-compatible subclass with covariant factory return types. Existing code continues to compile; new code should use the new name. |
| Module artifact `ph-schematron-pure` | **Unchanged** &mdash; artifactId stays `ph-schematron-pure` for source compatibility. The on-disk module folder is `ph-schematron-pure-xpath/` to reflect the new naming. |
| Module artifact `ph-schematron-pure-saxon` (introduced earlier in the v10 cycle) | Renamed to `ph-schematron-pure-xslt`. Folder renamed to `ph-schematron-pure-xslt/`. |
| Class `com.helger.schematron.puresaxon.SchematronResourceSaxon` | Renamed to `com.helger.schematron.purexslt.SchematronResourcePureXSLT`. Package and class both renamed. No alias kept &mdash; the module was new in v10, no v9 consumers exist. |
| Maven plugin / Ant task `schematronProcessingEngine` values | `pure-xpath` and `pure-xslt` added. `pure` is preserved as an alias for `pure-xpath`. The pre-merge id `pure-saxon` is accepted as a legacy alias for `pure-xslt`. |

`SchematronResourcePure` &rarr; `SchematronResourcePureXPath` is **optional**: the old name continues to work, just emits a deprecation warning at the type declaration site. Adopt the new name when convenient.

### New module: `ph-schematron-isosch`

The "SCH &rarr; XSLT preprocessing" half of `ph-schematron-xslt` (the ISO Schematron stylesheet chain `iso_dsdl_include.xsl` &rarr; `iso_abstract_expand.xsl` &rarr; `iso_svrl_for_xslt2.xsl`) was extracted into a new module `ph-schematron-isosch`. `ph-schematron-xslt` keeps only the "apply a pre-built XSLT to an XML instance" side.

| What | v9.2 location | v10 location |
|------|---------------|--------------|
| `com.helger.schematron.sch.SchematronResourceSCH` | `ph-schematron-xslt` | `ph-schematron-isosch` |
| `com.helger.schematron.sch.SchematronProviderXSLTFromSCH` | `ph-schematron-xslt` | `ph-schematron-isosch` |
| `com.helger.schematron.sch.SchematronResourceSCHCache` | `ph-schematron-xslt` | `ph-schematron-isosch` |
| `com.helger.schematron.sch.TransformerCustomizerSCH` | `ph-schematron-xslt` | `ph-schematron-isosch` |
| `com.helger.schematron.sch.EStepSCH` | `ph-schematron-xslt` | `ph-schematron-isosch` |
| `external/schematron/20100710-xslt2/*.xsl` | `ph-schematron-xslt` | `ph-schematron-isosch` |
| `com.helger.schematron.xslt.SchematronResourceXSLT` | `ph-schematron-xslt` | `ph-schematron-xslt` (unchanged) |
| `com.helger.schematron.xslt.SchematronProviderXSLTPrebuild` | `ph-schematron-xslt` | `ph-schematron-xslt` (unchanged) |

Package names are **not** changed &mdash; only the Maven artifact moves. If your code uses `SchematronResourceSCH`, add the new dependency:

```xml
<dependency>
  <groupId>com.helger.schematron</groupId>
  <artifactId>ph-schematron-isosch</artifactId>
  <version>10.0.0</version>
</dependency>
```

If you only use `SchematronResourceXSLT` (apply a pre-built XSLT), you continue depending on `ph-schematron-xslt` and need nothing new.

### New module: `ph-schematron-model`

The engine-agnostic data model, SCH XML reader/writer, error handler types and the preprocessor were extracted from `ph-schematron-pure` into a new module `ph-schematron-model`. The bound-schema, binding, XPath and validation layers stay in `ph-schematron-pure`. The packages were also **renamed** to drop the `.pure.` segment (it no longer reflects the artifact they live in).

| v9.2 package | v10 package | New artifact |
|--------------|-------------|--------------|
| `com.helger.schematron.pure.model` | `com.helger.schematron.model` | `ph-schematron-model` |
| `com.helger.schematron.pure.exchange` | `com.helger.schematron.exchange` | `ph-schematron-model` |
| `com.helger.schematron.pure.errorhandler` | `com.helger.schematron.errorhandler` | `ph-schematron-model` |
| `com.helger.schematron.pure.preprocess` | `com.helger.schematron.preprocess` | `ph-schematron-model` |

To enable the preprocessor to live in `ph-schematron-model` without dragging the binding/bound layers along, the string-level transformation methods of `IPSQueryBinding` (`getNegatedTestExpression`, `getStringReplacementMap`, `getWithParamTextsReplaced`) were promoted to a new engine-agnostic super-interface `com.helger.schematron.model.IPSQueryBindingTransform`. `IPSQueryBinding` in `ph-schematron-pure` now extends `IPSQueryBindingTransform`. `PSPreprocessor`'s constructor parameter, field type and `getQueryBinding()` return type are now `IPSQueryBindingTransform`. Existing callers passing an `IPSQueryBinding` instance keep working unchanged (Liskov substitution); only callers that explicitly typed a variable as the result of `getQueryBinding()` may need to widen back via cast or update the variable type.

If your code references any of the renamed packages, update the imports. A single sed pass works for typical code bases:

```bash
find . -name '*.java' -type f -print0 | xargs -0 sed -i.bak \
  -e 's|com\.helger\.schematron\.pure\.model\.|com.helger.schematron.model.|g' \
  -e 's|com\.helger\.schematron\.pure\.exchange\.|com.helger.schematron.exchange.|g' \
  -e 's|com\.helger\.schematron\.pure\.errorhandler\.|com.helger.schematron.errorhandler.|g' \
  -e 's|com\.helger\.schematron\.pure\.preprocess\.|com.helger.schematron.preprocess.|g'
```

Consumers that depend on `ph-schematron-pure` get the new module transitively and do not need a new explicit Maven dependency. Consumers that only need to read, write, preprocess or hold the Schematron data model without validating may depend on `ph-schematron-model` directly &mdash; it is much smaller than `ph-schematron-pure` (no Saxon, no binding, no XPath evaluation).

### New reactor order

```
ph-schematron-testfiles
ph-schematron-api
ph-schematron-xslt
ph-schematron-isosch     (new)
ph-schematron-schxslt
ph-schematron-schxslt2
ph-schematron-model      (new)
ph-schematron-pure
ph-schematron-validator
ph-schematron-maven-plugin
ph-schematron-ant-task
```

## v9.1 &rarr; v9.2

v9.2 only affects `ph-schematron-pure`. All other modules (`ph-schematron-api`, `ph-schematron-xslt`, `ph-schematron-schxslt`, `ph-schematron-schxslt2`, `ph-schematron-maven-plugin`, `ph-schematron-ant-task`, `ph-schematron-validator`) are source-compatible.

### What changes

`ph-schematron-pure` was migrated from the JAXP XPath API (`javax.xml.xpath.*`, internally limited to XPath 1.0) to the Saxon s9api (`net.sf.saxon.s9api.*`). Schematron expressions are now compiled and evaluated as **XPath 3.1** by default.

The user-facing entry points keep their DOM signatures:

* `SchematronResourcePure.applySchematronValidationToSVRL(org.w3c.dom.Node, String)` — unchanged.
* `SchematronResourcePure.getSchematronValidity(org.w3c.dom.Node, String)` — unchanged.
* `IPSValidationHandler` — still receives `org.w3c.dom.Node` / `NodeList`. Existing implementations of this interface require no changes.
* `IPSErrorHandler` — unchanged.

If you only call into these entry points, you do **not** need any source change. You may want to review your Schematrons for XPath 1.0 quirks though — see "Behavioural change" below.

### XPath configuration (`IXPathConfig` / `XPathConfigBuilder`)

All JAXP-typed methods on `XPathConfigBuilder` were removed:

| Old (9.1)                                | New (9.2)                                                           |
|------------------------------------------|---------------------------------------------------------------------|
| `setXPathFactory(javax.xml.xpath.XPathFactory)` | `setProcessor(net.sf.saxon.s9api.Processor)`                  |
| `setXPathFactoryClass(...)`              | `setProcessor(new Processor(false))` etc.                           |
| `setGlobalXPathFactory(String)`          | (removed — no longer relevant)                                      |
| `setXPathVariableResolver(javax.xml.xpath.XPathVariableResolver)` | `addExternalVariable(QName, XdmValue)` / `addAllExternalVariables(Map)` |
| `setXPathFunctionResolver(javax.xml.xpath.XPathFunctionResolver)` | `addExtensionFunction(net.sf.saxon.s9api.ExtensionFunction)` / `addAllExtensionFunctions(Iterable)` |

The XPath language version is now an enum, `EXPathVersion`, with values `XPATH_1_0`, `XPATH_2_0`, `XPATH_3_0`, `XPATH_3_1` (default), `XPATH_4_0`. Set it via `XPathConfigBuilder.setXPathVersion(EXPathVersion)`; it ends up on `XPathCompiler.setLanguageVersion(String)`.

### Custom XPath functions

JAXP `XPathFunction` / `MapBasedXPathFunctionResolver` (from ph-commons) are no longer wired into the engine. Implement [`net.sf.saxon.s9api.ExtensionFunction`](https://www.saxonica.com/documentation12/javadoc/net/sf/saxon/s9api/ExtensionFunction.html) instead. Arguments arrive as `XdmValue[]` (instead of `List<Object>` of DOM `Node`s), and the result is an `XdmValue`.

Example (old, 9.1):

```java
final MapBasedXPathFunctionResolver fns = new MapBasedXPathFunctionResolver ();
fns.addUniqueFunction ("http://example/ns", "my-count", 1, args -> {
    final List<?> arg = (List<?>) args.get (0);
    return Integer.valueOf (arg.size ());
});
final IXPathConfig cfg = new XPathConfigBuilder ().setXPathFunctionResolver (fns).build ();
```

Example (new, 9.2):

```java
final IXPathConfig cfg = new XPathConfigBuilder ()
    .addExtensionFunction (new ExtensionFunction () {
        public QName getName ()                   { return new QName ("http://example/ns", "my-count"); }
        public SequenceType [] getArgumentTypes () { return new SequenceType [] { SequenceType.ANY }; }
        public SequenceType getResultType ()      { return ItemType.INTEGER.one (); }
        public XdmValue call (final XdmValue [] a) { return new XdmAtomicValue (a[0].size ()); }
    })
    .build ();
```

### External variables

JAXP `XPathVariableResolver` is gone. Bind external variables on the builder:

```java
final IXPathConfig cfg = new XPathConfigBuilder ()
    .addExternalVariable (new QName ("my-var"), new XdmAtomicValue ("hello"))
    .build ();
```

### `XQueryAsXPathFunctionConverter`

`loadXQuery(InputStream)` now returns `ICommonsList<ExtensionFunction>` (was `MapBasedXPathFunctionResolver`). Feed the list straight into the builder:

```java
final IXPathConfig cfg = new XPathConfigBuilder ()
    .addAllExtensionFunctions (new XQueryAsXPathFunctionConverter ().loadXQuery (xqStream))
    .build ();
```

The wrapper around `UserFunction` now exposes the actual declared argument and result `SequenceType`s, so Saxon performs automatic coercion (atomization, cardinality checks, type promotion) for free — this resolves the long-standing `DOMNodeWrapper cannot be cast to AtomicValue` problem when calling e.g. `functx:are-distinct-values(...)`.

### Internal API surface

If you subclass or directly consume the bound-schema internals, note:

* `PSXPathBoundSchema`, `PSXPathBoundRule`, `PSXPathBoundAssertReport`, `PSXPathBoundElement`, `PSXPathVariables`, `IPSXPathVariables` now hold `net.sf.saxon.s9api.XPathExecutable` instead of `javax.xml.xpath.XPathExpression`.
* `XPathLetVariableResolver` no longer implements `javax.xml.xpath.XPathVariableResolver`. It is a per-thread `QName` → `XdmValue` store used by the bound schema.
* `XPathEvaluationHelper` is reshaped around `XPathExecutable` / `XdmItem` / `XdmValue`. The DOM-returning variants (`evaluateAsNodeList`, etc.) are gone; use `evaluateAsXdmNodes(...)` or `evaluate(...)`.
* A new `XPathEvaluationContext` (thread-local) is published. The bound schema installs one per `validate(...)` call; the SVRL handler uses it.

### Behavioural change: XPath 1.0 → XPath 3.1

Schematrons that target XPath 2.0 / 3.0 / 3.1 in their `queryBinding` attribute (the common case) work as written. The engine no longer silently accepts XPath-1.0 quirks though:

* `eq` / `ne` / `lt` / `le` / `gt` / `ge` are now value comparisons (previously syntax errors that were tolerated by some configurations).
* Functions that don't exist in the selected XPath version fail at bind time with a clear compile error.
* String coercion of node sequences follows XPath 2.0+ rules.

If your Schematron uses a 1.0-only construct, set `XPathConfigBuilder.setXPathVersion(EXPathVersion.XPATH_1_0)` to keep the legacy semantics.

### Saxon TinyTree input path

`SchematronResourcePure.getAsNode(...)` now parses the input XML straight into a Saxon TinyTree (via `Processor.newDocumentBuilder()`) and presents it as a DOM facade (`net.sf.saxon.dom.NodeOverNodeInfo` / `DocumentOverNodeInfo`). All overloads of `applySchematronValidationToSVRL`, `getSchematronValidity` and `applySchematronValidation` that take a `Source` or `IHasInputStream` benefit automatically. Caveats:

* If you have a custom XML `EntityResolver` configured on the resource, the TinyTree path is bypassed and the previous DOM parsing route is used so the resolver still works.
* The `org.w3c.dom.Node` returned by `getAsNode(...)` in the fast path is Saxon's **read-only** DOM facade. Code that mutates the returned DOM will hit `NOT_SUPPORTED_ERR`. Read-only consumers (XPath, traversal, serialisation) are unaffected.
* Overloads that take a pre-built `org.w3c.dom.Node` keep their existing behaviour (the engine wraps the DOM via Saxon's `DocumentWrapper`).

### `<let>` element body

`<let>` elements without a `value` attribute now have their body text picked up as a plain XPath expression — fixes [#189](https://github.com/phax/ph-schematron/issues/189). Plain XPath in the body works (e.g. `<let name="cnt">count(item)</let>`). XSLT-instruction bodies (`<xsl:for-each>`, `<xsl:value-of>`, …) still cannot be executed by the pure engine; they now produce a clear warning naming the offending child element instead of the cryptic `<let> has no 'value'` failure. If you need full XSLT-body support, use `SchematronResourceSCH` / `SchematronResourceXSLT` for now.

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
