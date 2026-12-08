# ZPack file specification

## Introduction

The ZPack file format provides a means of sharing and providing one or more changes to an arbitrary game file in a manner that focuses on extensibility, ease of access, dynamic inclusion, and developer enforcement.

## Purpose

Existing formats provide either full change contracts or hyper-specific targets. ZPack aims to provide arbitrary, optional subcontracts grouped in a single container. The ZPack format does not seek to replace patch files for standalone projects; it intends to serve the niche of individual customization for projects such as randomizers.

## Implementation

ZPack packages shall be bundled as a ZIP archive and given the `.zpack` file extension. The structure of the archive shall be:

```
FILE.zpack
├── manifest.xml
└── assets/
   ├── [user defined]
   └── ...
```

A program that accepts ZPack files (a consumer) shall be allowed to reject, amend, reformat, or repurpose any payload item contained in the package.

## Manifest files

The payload of a ZPack file shall be understood as a set of directions defined by a `manifest.xml` at the root of the archive.

The root node of the manifest file is a `zpack` element that imports a published ZPack schema. The root must contain the `version` attribute matching said schema. The `zpack` element contains two child elements:

- `meta` &mdash; containing information about the package itself
- `contents` &mdash; the payloads of the package

Usage of the `contents` element is considered optional. Lack of contents shall be understood as representing no change. The meta information of such a package should express what this default is.

### meta

The `meta` element contains child elements for the following:

* `name` *(required)* &mdash; the name of the package
* `author` &mdash; the author of the package
* `version` &mdash; the package version
* `game` &mdash; the target game, etc.

The `meta` element allows a child element named `tags` containing any number of arbitrary, user-defined key-value pairs.

Example:

```xml
  <meta>
    <name>My Sprite</name>
    <author>Me</author>
    <version>5.6</version>
    <game>Zelda 7</game>
    <tags>
      <Gender>Female</Gender>
      <Age>11</Age>
    </tags>
  </meta>
```

#### version

The version element must be a valid semantic version string of between 1 and 4 (inclusive) numeric strings separated by dots with an optional `v` prefix, optional `-` alphanumeric suffix, and/or optional `+` alphanumeric suffix.

*Examples of valid versions:*

- `1`
- `1-yes`
- `v1.0`
- `v1.2.3.4`
- `10.200.3000-alpha+wednesday`
- `v09.08.13.001-a-1.b-2.c-3+a.b.c`

### contents

The `contents` element contains any number of child elements declaring optional payloads.

A payload item is declared as an element of a specific name indicating its type.

Valid payload elements are:

* `<file>[path]</file>` &mdash; contents of the element (`[path]`) are a path relative to the `assets/` directory of the archive and read as binary data. A path that resolves to a location outside of the `assets/` directory shall be considered an error and must be rejected. Only forward slashes (`/`) may be used as path separators.
* `<inline>[text]</inline>` &mdash; the contents of the element are text data for the consumer to parse.

*Example:*
> `<file>sprite.bin</file>` locates the file `assets/sprite.bin` in the archive

Elements nested directly in the `contents` element must include a `target` attribute declaring the intended destination(s) of the payload.

The ZPack specification does not define valid target values and leaves derived formats for individual projects.

Payload items may optionally include meta-data attributes to describe the payload:

* `name` &mdash; the name of the payload
* `author` &mdash; the original author of the payload

Payload items may optionally include custom attributes to communicate tool-specific properties. Custom attributes must be scoped explicitly to a namespace. All no-namespace attributes are considered reserved.

The namespace `zpack` shall be reserved.

Tool makers and communities shall define their own namespaces and properties.

#### Absolute payloads

An absolute payload is declared as a payload item nested directly inside the `contents` element. Absolute payload elements must include a `target` attribute to be read by the consumer.

#### Selection payloads

A selection payload is declared with a `choice` element containing at least one payload item. Selection payload elements must include a `target` attribute to be read by the consumer. The consumer shall select zero or more elements from the set by any means it chooses.

Payload items in a selection must not include the `target` attribute.

#### target

The target attribute of an item shall be standardized to the NCName XML Schema data type:

* Must begin with a letter or underscore (`_`)
* May only include letters, numbers, underscores, hyphens, periods, and modifiers

Target attributes must be unique among direct children of the contents element.

### groups

Items may be grouped together using the `group` element. Targets within a group must be unique both among themselves, among root payloads, and among payloads of other groups.

Groups may be turned into a **group selection** by placing them under a `groupChoice` element. Target uniqueness of selectable groups shall be unique amongst their own members, as well as payloads and choices at the same level as the selection element, and the children of groups at the same level as the selection element. Uniqueness across different groups of the same selection element shall not be enforced.

Target uniqueness cannot be validated until all selections are made. *Example: a manifest defines two separate group selection elements each with the same target. End example.* In such cases, the consumer is responsible for collision resolution.


Groups shall not contain other groups or group selections.
