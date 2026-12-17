# ZPack file specification

## Introduction

The ZPack file format provides a means of sharing and providing one or more modifications to an arbitrary game file in a manner that focuses on extensibility, ease of access, dynamic inclusion, and developer enforcement.

## Purpose

Existing formats provide either full change contracts or hyper-specific targets. ZPack aims to provide arbitrary, optional contracts grouped in a single container. The ZPack format does not seek to replace patch files for standalone projects; it intends to serve the niche of individual customization for projects such as randomizers.

The ZPack format bundles modifications as declarative payloads, providing the following benefits:

- **Developer oversight** &ndash; modifications can be validated and rejected individually.
- **User accessibility** &ndash; human-readable names decrease the technical knowledge required to create packages.
- **Simpler consumption** &ndash; single-file packages are easy to share and upload; user interfaces are simplified.
- **Future proofing** &ndash; packages remain valid across game versions; only applications that apply packages require an update.

## Definitions

- **asset** &ndash; content or file to be inserted
- **consumer** &ndash; application that reads and/or applies ZPack files
- **implementer** &ndash; application that generates ZPack files
- **package** &ndash; `.zpack` file conforming to this specification
- **payload** &ndash; declaration of asset
- **user** &mdash; individual creating or applying packages via application

This specification uses the following XML terminology: **element**, **attribute**, **contents**.

## Implementation

Packages shall be bundled as a ZIP archive and assigned the `.zpack` file extension. The structure of the archive shall be:

```
FILE.zpack
├── manifest.xml
└── assets/
   ├── [user defined]
   └── ...
```

Implementers shall be responsible for protecting users against known ZIP and XML attack vectors.

## Manifest files

The manifest shall be an XML file named `manifest.xml` at the root of the archive. XML is chosen over other serialization formats for its expressive semantics and mature schema validation. A package must contain a manifest.

The root of a manifest file shall be a `zpack` element in the `https://alttpr.com/zpack` namespace (`xmlns="https://alttpr.com/zpack"`). The root must contain the `version` attribute. The `zpack` node may reference a published ZPack schema for said version.

The `zpack` element allows two elements as its children.

### meta

The manifest's `zpack` element must include the `meta` element which provides information about the package itself.

The `meta` element must contain the following child elements:

* `name` &ndash; the name of the package

The `meta` element may contain the following child elements:

* `author` &ndash; the author of the package
* `version` &ndash; the package version
* `game` &ndash; the target game, etc.
* `properties` &ndash; user-defined key-value pairs

> *Example:* The snippet below is a valid package metadata block.
>
> ```xml
> <meta>
>   <name>My Sprite</name>
>   <author>Suzu</author>
>   <version>5.6</version>
>   <game>Zelda 27</game>
>   <properties>
>     <Gender>Female</Gender>
>     <Age>11</Age>
>     <Cuteness>99</Cuteness>
>   </properties>
> </meta>
> ```
>
> *End example.*

#### name

The `name` element shall contain a name for the package. This name should be concise and human-readable. The `name` element must be included.

#### author

The `author` element shall declare the individual(s) who compiled and/or created the package irrespective of the authorship of the payloads within. If a package contains multiple authors, their names should be comma-separated.

The `author` element may be omitted.

#### version

The `version` element shall contain a valid semantic or simplified versioning string of between 1 and 4 (inclusive) numeric strings separated by dots with an optional `v` or `V` prefix, optional `-` alphanumeric suffix, and/or optional `+` alphanumeric suffix.

The `version` element may be omitted.

> *Example:* The strings below are valid versioning strings.
>
> - `1`
> - `1-yes`
> - `v1.0`
> - `v1.2.3.4`
> - `10.200.3000-alpha+wednesday`
> - `V09.08.13.001-a-1.b-2.c-3+a.b.c`
>
> *End example.*

#### game

The `game` element shall describe the target game or project the package is intended for.

The `game` element may be omitted.

#### properties

The `properties` element may contain any number of arbitrary, user-defined key-value pairs as child elements. Children of the `properties` element must only contain simple content and no child elements themselves. This shall be enforced by implementers of the specification, as it cannot be enforced with schema alone.

The `properties` element may be omitted.

### Package contents

The `contents` element may contain any number of payload, selection, group, and/or group selection elements.

The `contents` element may be omitted. An omitted `contents` element shall be understood as representing no change. The metadata of such a package shall express what this lack of change embodies.

Payloads shall be treated as individual requests to a consumer. Consumers may reject, amend, reformat, or repurpose any payload contained in the package.

### Payload elements

A **payload element** is any element that directly declares a payload.

Valid payload elements:

- `file`
- `hex`
- `text`

#### file

The contents of a `file` element shall be a path relative to the `assets/` folder of the archive and read as binary data. The contents of a `file` element must not be empty.

> `<file>[path]</file>`

A path that resolves to a location outside of the `assets/` folder shall be considered invalid and must be rejected. Only forward slashes (`/`) shall be used as path separators.

All paths referenced by file payloads must exist in the `assets/` folder.

The following characters must be rejected from file paths:

- Illegal path characters: `<` `>` `:` `"` `|` `?` `*`
- Windows-only path separator: `\`
- Unicode `General_Category=Other`: `\t` `\n` *etc.*

File paths must be rejected if they do not meet all the following criteria:

- Spaces must not appear immediately before or after a separator.
- Paths must not use relative navigation such as `.` and `..`.

> *Example:* The snippet below declares a file payload that is located at `assets/sprite.bin` in the archive.
>
> `<file>sprite.bin</file>`
>
> *End example.*

#### hex

The contents of a `hex` element shall be ASCII-encoded bytes without spaces. The number of hexadecimal digits shall be even. The contents of a `hex` element must not be empty.

`<hex>[values]</hex>`

Bytes should be listed in the order that they will be inserted into the target game's binary.

Hex elements should not be used for payloads larger than 64 bytes.

> *Example:* The snippet below declares a payload of 4 bytes: [0xAB, 0xCD, 0x01, 0x23].
>
> `<hex>ABCD0123</hex>`
>
> *End example.*

#### text

The contents of a `text` element shall be text data for the consumer to parse. The contents of a `text` element may be empty.

`<text>[text]</text>`

> *Example:* The snippet below declares a textual payload of "i love monkeys".
>
> `<text>i love monkeys</text>`
>
> *End example.*

### Payload metadata

Payload elements may include descriptive metadata attributes:

* `name` &ndash; the name of the payload. This name should be concise and human-readable.
* `author` &ndash; the original author of the payload

> *Example:* The `text` element below contains metadata that provides a name for the payload and its author.
>
> `<text name="Loud" author="Sally">EXAMPLE</text>`
>
> *End example.*

### Payload selections

A **payload selection** is declared with a `choice` element, which must include the `target` attribute and at least one child payload element. The consumer may select one or more elements from the collection by any means.

The children of a `choice` element must not include the `target` attribute.

A `choice` element must only include payload elements.

Payload selections may contain a `name` attribute to describe its options. This name should be concise and human-readable.

> *Example:* The `choice` element below contains three options.
>
> ```xml
> <choice name="Cool" target="example">
>   <text name="Placeholder">Lorem ipsum</text>
>   <text>Lorem ip s'more</text>
>   <text name="Bob" author="Frank">Bob</text>
> </choice>
> ```
>
> *End example.*

### Groups

#### Payload groups

Items may be grouped together using a `group` element.

The targets of children in a group element must be unique against the following:

- Payloads and payload selections that are siblings of the parent group
- Siblings of the same parent group
- Children of siblings groups when the group is not the child of a `groupChoice`

Groups may contain a `name` attribute to describe the contents within. This name should be concise and human-readable.

Groups must only contain payload elements and/or `choice` elements as children.

### Group selections

Groups may be collected into a **group selection** declared with a `groupChoice` element.

Groups selections must only contain `group` elements as children.

Group selections may contain a `name` attribute to describe its options. This name should be concise and human-readable.

The targets within a selectable group must be unique amongst said group's members, as well as payloads, choices, and descendents of groups at the same level as the enclosing group selection element.

In the following cases, target uniqueness cannot be enforced during manifest validation:

* Children of groups of a single group selection
* Children of groups of different group selections

In such cases, the consumer shall be responsible for collision resolution, as target uniqueness cannot be validated until all selections are made.

> *Example:* The snippet below is valid in the schema as conflicts can not occur until the consumer has made a selection.
>
> ```
> <groupChoice>
>   <group>
>     <text target="A">...</text>
>     <text target="B">...</text>
>   </group>
>
>   <group>
>     <text target="A">...</text>
>   </group>
>
>   <group>
>     <text target="B">...</text>
>   </group>
> </groupChoice>
>
> <groupChoice>
>   <group>
>     <text target="B">...</text>
>   </group>
>
>   <group>
>     <text target="C">...</text>
>   </group>
> </groupChoice>
> ```
>
> *End example.*

### Targeting

The target attribute of an item shall be standardized to the NCName XML Schema data type:

* Must begin with a letter or underscore (`_`)
* Must only include letters, numbers, underscores, hyphens, periods, and modifiers

Target attributes must be unique among direct children of the contents element.

The ZPack specification does not define valid target values and leaves derived formats to individual projects.

#### Absolute payloads

An absolute payload is a payload element that is a direct child of a `contents` or `group` element. Absolute payload elements must include the `target` attribute.

### Extensions

The descendents of the contents element may be extended with custom extension attributes. Extension attributes must be scoped explicitly to a namespace. No-namespace attributes shall be considered reserved.

The namespace name `https://alttpr.com/zpack` and prefix 'zpack' shall be reserved. The URI shall not be interpreted as an indication of target game or project. `alttpr` is chosen as the organization that designed the format.

Tool-makers and communities shall be responsible for defining and adjudicating extension namespaces and attributes contained therein. Guidelines on creating an extension are provided in [EXTENSIONS.md](EXTENSIONS.md).

> *Example:* The tag below declares a custom namespace and prefix.
>
> `<zpack version="1.0" xmlns="https://alttpr.com/zpack" xmlns:mygame="urn:zpack/mygame">`
>
> *End example.*

## Assets

All file assets must be located in the `assets/` folder. Packages that contain no file assets may omit the `assets/` folder.

The `assets/` folder should not include files that are not referenced in the manifest.

File assets shall be stored as binary data irrespective of their intended format. File assets containing text should use UTF-8 encoding and omit the BOM (byte order mark).
