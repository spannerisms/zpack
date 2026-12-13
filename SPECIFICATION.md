# ZPack file specification

## Introduction

The ZPack file format provides a means of sharing and providing one or more changes to an arbitrary game file in a manner that focuses on extensibility, ease of access, dynamic inclusion, and developer enforcement.

## Purpose

Existing formats provide either full change contracts or hyper-specific targets. ZPack aims to provide arbitrary, optional contracts grouped in a single container. The ZPack format does not seek to replace patch files for standalone projects; it intends to serve the niche of individual customization for projects such as randomizers.

## Implementation

Packages shall be bundled as a ZIP archive and assigned the `.zpack` file extension. The structure of the archive shall be:

```
FILE.zpack
├── mimetype
├── manifest.xml
└── assets/
   ├── [user defined]
   └── ...
```

A program that accepts ZPacks (a consumer) may reject, amend, reformat, or repurpose any payload contained in the package.

The first entry of the archive must be named `mimetype` and contain the ASCII contents `alttpr/zpack`. This file must be stored with compression method 0 (uncompressed) and contain no extra fields. The magic string shall not be interpreted as an indication of target game or project. `alttpr` is chosen as the organization that designed the format.

Implementers of this specification shall be responsible for protecting users against known ZIP and XML attack vectors.

## Manifest files

The files of a package shall be understood as a series of requests declared by a `manifest.xml` at the root of the archive.

The root node of the manifest file shall be a `zpack` element that imports a published ZPack schema. The root must contain the `version` attribute matching said schema. The `zpack` element allows two child element.:

### meta

A package must include a `meta` element which provides information about the package itself.

The `meta` element must contain the following child elements:

* `name` &mdash; the name of the package

The `meta` element may also contain the following child elements:

* `author` &mdash; the author of the package
* `version` &mdash; the package version
* `game` &mdash; the target game, etc.
* `tags` &mdash; user-defined key-value pairs

#### version

The contents of the version element must be a valid semantic or simplified versioning string of between 1 and 4 (inclusive) numeric strings separated by dots with an optional `v` or `V` prefix, optional `-` alphanumeric suffix, and/or optional `+` alphanumeric suffix.

*Examples of valid version strings:*

- `1`
- `1-yes`
- `v1.0`
- `v1.2.3.4`
- `10.200.3000-alpha+wednesday`
- `V09.08.13.001-a-1.b-2.c-3+a.b.c`

*End examples.*

#### tags

The `tags` element may contain any number of arbitrary, user-defined key-value pairs.

> *Example:*
> ```xml
>  <meta>
>    <name>My Sprite</name>
>    <author>Suzu</author>
>    <version>5.6</version>
>    <game>Zelda 27</game>
>    <tags>
>      <Gender>Female</Gender>
>      <Age>11</Age>
>      <Cuteness>99</Cuteness>
>    </tags>
>  </meta>
> ```
> *End example.*

### contents

The `contents` element may contain any number of child elements declaring payloads.

Packages may omit the `contents` element. An omitted contents element shall be understood as representing no change. The metadata of such a package shall express what this lack of change embodies.

A payload item is declared as an element where the element type declares the payload type.

Valid payload elements are detailed in the following sections.

#### file

`<file>[path]</file>`

The contents of a file payload element shall be a path relative to the `assets/` directory of the archive and read as binary data.

A path that resolves to a location outside of the `assets/` directory shall be considered invalid and must be rejected. Only forward slashes (`/`) may be used as path separators. The contents of a `file` element must not be empty.

The following characters must be rejected from file paths:

- Illegal path characters: `<` `>` `:` `"` `|` `?` `*`
- Windows-only path separator: `\`
- Unicode `General_Category=Other`: `\t` `\n` *etc.*

File paths must be rejected if they do not meet all the following criteria:

- Spaces must not appear immediately before or after a separator.
- Paths must not use relative navigation such as `.` and `..`.

> *Example: `<file>sprite.bin</file>` locates the file `assets/sprite.bin` in the archive. End example.*

#### hex

`<hex>[values]</hex>`

The contents of a hex payload element shall be ASCII-encoded bytes without spaces. The contents of a `hex` element must not be empty. Bytes should be listed in the order that they will be inserted into the target game's binary.

Hex elements should not be used for payloads larger than 64 bytes.

>*Example: `<hex>ABCD0123</hex>` End example.*

#### inline

`<inline>[text]</inline>`

The contents of an `inline` payload element shall be text data for the consumer to parse. The contents of an `inline` element may be empty.

> *Example: `<inline>i love monkeys</inline>` End example.*

#### Payload element usage

The ZPack specification does not define valid target values and leaves derived formats to individual projects.

Payload elements may include descriptive metadata attributes:

* `name` &mdash; the name of the payload
* `author` &mdash; the original author of the payload

Payload elements may include custom attributes to communicate tool-specific properties. Custom attributes must be scoped explicitly to a namespace. No-namespace attributes shall be considered reserved.

The namespace `zpack` shall be reserved.

Tool makers and communities shall be responsible for defining and adjudicating custom namespaces and attributes therein.

#### Absolute payloads

An absolute payload is declared as a payload elements that is a direct child of a `contents` or `group` element. Absolute payload elements must include a `target` attribute.

#### choice

A **payload selection** is declared with a `choice` element containing a `target` attribute and at least one child payload element. The consumer may select one or more elements from the collection by any means.

Payload items in a selection must not include a `target` attribute.

#### target

The target attribute of an item shall be standardized to the NCName XML Schema data type:

* Must begin with a letter or underscore (`_`)
* Must only include letters, numbers, underscores, hyphens, periods, and modifiers

Target attributes must be unique among direct children of the contents element.

### group

Items may be grouped together using the `group` element. Targets within a group must be unique both among themselves, among root payloads, and among payloads of other groups.

### groupChoice

Groups may be collected into a **group selection** declared by the `groupChoice` element. Target within a selectable group must be unique amongst said groups members, as well as payloads and choices at the same level as the selection element, and the children of groups at the same level as the selection element. Uniqueness across different groups of the same selection element shall not be enforced by manifest validation.

Target uniqueness cannot be validated until all selections are made. *Example: a manifest defines two separate group selection elements each with the same target. End example.* In such cases, the consumer shall be responsible for collision resolution.

Groups shall not contain other groups or group selections.
