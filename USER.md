# AsciiDoc + PlantUML to PDF

A proof of concept: Maven renders an AsciiDoc document that holds PlantUML code into a PDF, inside a devcontainer running GraalVM 25.

## Start the devcontainer

Open the folder in VS Code and choose **Reopen in Container**, or use the CLI:

```sh
devcontainer up --workspace-folder .
devcontainer exec --workspace-folder . bash
```

The container brings GraalVM CE 25, Maven 3.9, Graphviz and the DejaVu fonts.
The local Maven repository lives in the `asciidoc-plantuml-poc-m2` Docker volume, so dependencies survive a rebuild of the container.

## Render the PDF

```sh
mvn
```

`mvn` alone runs the default goal, `generate-resources`. The outputs are:

| Path | Content |
| --- | --- |
| `target/docs/index.pdf` | The rendered document |
| `target/generated-diagrams/*.svg` | One SVG per PlantUML block |

`mvn clean` removes both.

## Write documents

Every `.adoc` file under `src/docs/asciidoc` becomes a PDF of the same name. Files whose name starts with `_` are skipped, which makes them fit for `include::`.

A PlantUML diagram is a block of this form:

```asciidoc
[plantuml, diagram-name, svg]
....
@startuml
Alice -> Bob : hello
@enduml
....
```

The second attribute names the generated file, and the third is its format (`svg` or `png`).

## How it fits together

| Piece | Role |
| --- | --- |
| `asciidoctor-maven-plugin` | Runs Asciidoctor from Maven |
| `asciidoctorj-pdf` | The `pdf` backend |
| `asciidoctorj-diagram` | The `[plantuml]` block, enabled by `<require>asciidoctor-diagram</require>` |
| `asciidoctorj-diagram-plantuml` | PlantUML itself, as a jar: nothing to install |
| Graphviz (`dot`) | Layout of class, state and component diagrams. Sequence diagrams do not need it |

All versions are properties at the top of `pom.xml`.

## Known noise

Maven prints `sun.misc.Unsafe` deprecation warnings on JDK 25. They come from Maven's own Guice and are harmless.
