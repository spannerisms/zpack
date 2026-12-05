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

The root node of the manifest file is a `zpack` element with a required versioning attribute. The `zpack` element contains two child elements: `meta` and `contents`.

### meta

The `meta` element contains child elements for the following:

* `name` &mdash; the name of the package
* `author` &mdash; the author of the package
* `version` &mdash; the package version
* `target` &mdash; the target game, etc.

The `meta` element also allows a child element named `tags` that holds any number of arbitrary, user-defined key-value pairs.

Example:

```xml
  <meta>
    <name>My Sprite</name>
    <author>Me</author>
    <version>5.6</version>
    <target>Zelda 7</target>
    <tags>
      <Gender>Female</Gender>
      <Age>11</Age>
    </tags>
  </meta>
```

### contents

The `contents` element contains any number of child elements declaring optional payloads.

A payload item is declared as an `item` element with a `type` attribute.

`type="file"` declares the contents of the element as a path relative to the `assets/` directory of the archive and read it as binary data. A path that resolves to a location outside of the `assets/` directory shall be considered an error and be rejected.

*Example: `<item type="file">sprite.bin</item>` locates the file `assets/sprite.bin`.*

`type="inline"` declares the contents of the element as text data for the consumer to parse.

Elements nested directly in the `contents` element must include a `target` attribute declaring the intended destination(s) of the payload.

The ZPack specification does not define valid target values and leaves derived formats for individual projects.

Payloads optionally include meta-data to describe the payload:

* `name` &mdash; the name of the payload
* `author` &mdash; the original author of the payload

#### Absolute payloads

An absolute payload is declared as an `item` element nested directly inside the `contents` element. Absolute payload elements must include a `target` attribute to be read by the consumer and a `type` attribute indicating the type of payload.

#### Selection payloads

A selection payload is declared with a `choice` element containing at least one `item`. Selection payload elements must include a `target` attribute to be read by the consumer. The consumer shall pick one item from the set. Payload items in a selection shall not include the `target` attribute.

