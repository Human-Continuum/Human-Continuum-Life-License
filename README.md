Human Continuum Life License (HCLL)
===================
#### A license for technology that preserves, protects and nurtures life.

HCLL lets anyone use, modify and share software for free, including commercially. In return:

* The software must not be used for human rights abuse (including human trafficking), environmental destruction and pollution, or serious banned criminal activity such as drug trafficking.
* It must not be provided to any person or organization with a formal court, regulator, UN or sanctions finding against them for those acts.
* Every product built with it carries the same license forward.

Each version refines and improves the terms. A new version never removes a prohibition from an earlier one.

This is a source-available, ethical-use license. Because it restricts fields of use, it is not an OSI-approved open source license. It has not yet had legal review.

Versions
=====
| Version | Text | Status |
|---------|------|--------|
| 1.0 | [v1.0/LICENSE.md](v1.0/LICENSE.md) | Draft, pending legal review |

Published versions are immutable. Changes go into a new version folder and are listed in the [CHANGELOG](CHANGELOG.md).

Using HCLL in your project
=====
1. Copy the text of the version you want into a `LICENSE` file in your repository root.
2. Add the notice from Section 12 of the license to your README or source files.
3. Reference it as `LicenseRef-HCLL-1.0` where an SPDX identifier is needed. In a Maven `pom.xml`:

```xml
<licenses>
    <license>
        <name>Human Continuum Life License, Version 1.0</name>
        <url>https://github.com/Human-Continuum/human-continuum-life-license/blob/main/v1.0/LICENSE.md</url>
        <distribution>repo</distribution>
    </license>
</licenses>
```

Open items before 1.0 is final
=====
* Legal review.
* Governing law and venue (Section 10.4).
* Final copyright holder name.

Projects using HCLL
=====
* [Humano](https://github.com/Human-Continuum/Humano)
* Thoughts-Of-Things (`tot-commons`), planned for new releases.
