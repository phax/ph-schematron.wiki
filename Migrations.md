This page lists known traps and pit falls when migrating from one version to another.
It is highly recommended to only perform a step of one major version, and not skip a major version.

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
