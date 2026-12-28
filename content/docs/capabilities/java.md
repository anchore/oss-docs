+++
title = "Java"
description = "Java package analysis and vulnerability scanning capabilities"
weight = 160
type = "docs"
menu_group = "language"
+++

## Package analysis

{{< readfile file="/content/docs/capabilities/snippets/ecosystem/java/package.md" >}}

{{< readfile file="/content/docs/capabilities/snippets/ecosystem/java/syft-app-config.md" >}}

### Archives

When you scan a Java archive such as a Java Archive (JAR) or Web Application Archive (WAR), Syft's `java-archive-cataloger` looks for Maven metadata in the archive and in Java archives it contains.
For example, `META-INF/maven/.../pom.properties` can provide the group, artifact, and version of a packaged component.

Suppose `app.jar` contains an application and a library JAR, and the application's project object model (`pom.xml`) declares another dependency. The following scan inventories the application and the packaged library:

```bash
syft scan file:app.jar -o syft-json
```

If the same JAR is inside a `.tar.gz` file in `bundle/`, enable Syft's search of unindexed archives:

```bash
SYFT_PACKAGE_SEARCH_UNINDEXED_ARCHIVES=true syft scan dir:bundle -o syft-json
```

An unpacked directory is not the same input as a JAR. When you scan a source directory with a project `pom.xml`, `java-pom-cataloger` can provide project and declared dependency information. A declared dependency is not evidence that its library JAR is present. Use `foundBy` and the package's locations to distinguish these records from packaged components.

For a nested library in Syft JSON, `locations[].path` can point to the outer archive. The Java archive's `metadata.virtualPath` gives additional context about where the library was found inside it. Matching package URLs do not imply matching locations: two separate copies of the same JAR can have different paths.

## Vulnerability scanning

{{< readfile file="/content/docs/capabilities/snippets/ecosystem/java/vulnerability.md" >}}

{{< readfile file="/content/docs/capabilities/snippets/ecosystem/java/grype-app-config.md" >}}

## Next steps

- [Syft package analysis]({{< ref "docs/guides/sbom/getting-started" >}})
- [Grype vulnerability scanning]({{< ref "docs/guides/vulnerability/getting-started" >}})
