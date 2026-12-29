Anomaly published Blood 0.0.26 on December 28. The GitHub release notes describe a compatibility change in the systems language. When a struct or variant pattern lists a field by name alone, Blood now binds the field value to a local variable even when the name is uppercase. Code that intends to check the field against a constant or a unit variant must write the field name and its subpattern explicitly.

This can change behavior without a compiler error. Consider a match arm meant to handle only the READY status. If it previously relied on an uppercase shorthand field to compare against that value, the updated compiler can treat the name as a binding and take that arm for other statuses too. On upgrade, test both a value that should enter the arm and one that should fall through. A build by itself cannot verify that distinction.

Blood remains in pre-alpha. The release includes compiler archives for x86-64 and Arm64 Linux, Apple silicon Macs and experimental x86-64 Windows. Pin the toolchain version in CI while checking these behavior changes.

https://github.com/anomalyco/blood/releases/tag/v0.0.26
