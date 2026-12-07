# GroupWise WSDL Tools

`tools/wsdl2java.py` is a custom generator for the WSDL and XSD files in `wsdl/`.
`tools/wsdl2python.py` follows the same parser/model pipeline and emits Python code.

It is intentionally not a general-purpose WSDL compiler.

`wsdl/` holds the current GroupWise schema, version 1.14 (GroupWise 18.5.0 / 23.4 / 24.1).
`wsdl_old/` holds the older 2010/2011 schema the project used before.

What the Java generator produces:

- JAXB-annotated Java model classes for `types.xsd`, `methods.xsd`, and `events.xsd`
- service interfaces for the two WSDL port types
- Java 14 SOAP clients built on `java.net.http.HttpClient`
- a minimal Gradle project using JAXB as the only external runtime dependency

What the Python generator produces:

- the `gwsoap` package: dataclasses for `types`, `methods`, and `events`
- SOAP clients for the two WSDL port types (`gwsoap.service`)
- a `pyproject.toml`, so the output can be built and installed with pip

Usage:

```
python tools/wsdl2java.py --wsdl wsdl/groupwise.wsdl --output generated/groupwise-java14-client
```

The output project will be written to `generated/groupwise-java14-client` by default.

Python generator usage:

```
python tools/wsdl2python.py --wsdl wsdl/groupwise.wsdl --output generated/groupwise-python-client
```

The Python package will be written to `generated/groupwise-python-client` by default.

The generators never delete files. Delete the output directory before regenerating,
otherwise classes for types that were removed from the schema stay behind.

Building and installing the Python package and the Java jar is described in
`build_and_install.txt`; see also `README.py.md` and `RUN.java.md`.
Gradle 8.6 does not run on JDK 23, so build the Java client with JDK 17.

## loginRequest and its `version` element

`loginRequest` contains a `version` element (`xs:decimal`). It tells the POA which schema
version the client was written for, and the POA answers using that version of the schema.
A newer POA can serve an older schema version, so old clients keep working against new
servers. The SDK does not document what an older POA does when it receives a schema
version newer than its own, so do not send a version the target server does not support.

Schema versions, from the header of the current `groupwise.wsdl`:

| version | GroupWise release |
|---|---|
| 1.00 | base |
| 1.01 | 7.0.2 |
| 1.02 | 8.0.0 |
| 1.03 | 8.0.1 |
| 1.04 | 8.0.2 |
| 1.05 | 12.0.0 (2012) |
| 1.06 | 14.0.0 (2014) |
| 1.07 | 14.2.0 |
| 1.08 | 14.2.1 |
| 1.09 | 14.2.2, 18.0.0 – 18.1.1 |
| 1.10 | 18.2.0, 18.2.1 |
| 1.11 | 18.3, 18.3.1 |
| 1.12 | 18.4 |
| 1.13 | 18.4.1, 18.4.2 |
| 1.14 | 18.5.0, 23.4, 24.1 |

The schema marks `version` as required, but the generated clients treat it as optional and
leave it out unless you set it. Always set it explicitly.

Python:

```python
from decimal import Decimal

login_req = LoginRequest(
    auth=PlainText(username=user, password=password),
    language="en",
    version=Decimal("1.14"),
    application="MyApp",
)
login_resp = client.login(login_req)
print(login_resp.gw_version, login_resp.build)
```

Java:

```java
LoginRequest req = new LoginRequest()
        .setVersion(new BigDecimal("1.14"));
```

`loginResponse.gwVersion` and `loginResponse.build` report the server's GroupWise version.

Things to keep in mind when talking to older servers:

- Operations added in newer schema versions (for example `archive`, `moveItems` or `poll`) do not exist on older POAs.
- A few elements were renamed or retyped between schema versions. For example, `modifyPasswordRequest` uses `old`/`new` in old schemas and `oldPW`/`newPW` in current ones. A client generated from a newer WSDL may not interoperate with an older server for those operations.
- When a user logs in as a proxy, the proxying user's `version` also has to match the schema version of the target mailbox (GroupWise 2012 SP1 and later).

Reference: [GroupWise SDK – loginRequest](https://www.novell.com/documentation/groupwise18/gwsdk_web_services/data/b7m3i6m.html)
