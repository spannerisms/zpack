# Extending ZPack

> [!NOTE]
> This document is strictly informative.

## Extensions

This section provides recommendations to communities for designing a ZPack extension format.

&#x2705; **DO** provide a public, detailed specification.

&#x2705; **DO** provide a schema for XSD validation.

&#x274C; **DO NOT** duplicate or fork the ZPack schema.

Create a second schema only defining the extension attributes. Validate manifests against both the base ZPack schema and the extension. This is both simpler and future proof.

&#x2705; **DO** declare a custom namespace, even if the need is not immediate.

&#x2705; **DO** choose a URL associated with the project for its custom namespace.

Choose a stable URL owned by or associated with the target game or project. If there is no such URL, host the specification on a stable service such as GitHub and use its repository URL as the namespace.

&#x2705; **DO** choose a namespace prefix that unambiguously abbreviates your project.

&#x274C; **DO NOT** create a single extension for multiple titles unless they are strongly related.

The list below provides examples of strongly related games:

- *Pokémon Red* and *Pokémon Blue* &ndash; Released as a pair. Nearly identical apart from some version exclusive content.
- *The Legend of Zelda: Oracle of Ages* and *The Legend of Zelda: Oracle of Seasons* &ndash; Released as a pair to tell different parts of the same story. Playing both and trading secrets is required for full completion.

&#x2705; **DO** use your project name in `Title Case` as the value for the meta `<game>` element.

&#x2705; **DO** use `kebab-case` for extension attributes.

### Target names

&#x2705; **DO** use dot-scoping to organize targets.

&#x2705; **DO** use your namespace prefix as the root (leftmost) scope name.

&#x2705; **DO** use `kebab-case` for segment names.

Prefer separating words with hyphens for end-user readability. Keep names all lowercase.

| &#x2705; `kebab-case` | &#x274C; Avoid |
| ----- | ----- |
| **`sword-1`** | `sword1` |
| **`cool-name`** | `coolName` |
| **`big-car`** | `big_car` |

&#x2705; **DO** use standardized terms and abbreviations for common types and domains.

The table below provides recommended terms and abbreviations.

| Term | Meaning | Usage |
| ------------ | ------- | ----- |
| `player` | player | Main character controlled by user |
| `gfx` | graphics | Graphics or bitmap data |
| `pal` | palette | Color data |
| `bg` | background | Background-specific assets |
| `spr` | sprite | Sprite-specific assets |
| `msg` | message | Game dialog |

&#x2139; **CONSIDER** providing legacy targets when replacing an established format.

&#x2705; **DO** use engine ID values when they are contiguous and the set is large.

| &#x2705; Engine ID | &#x274C; Not |
| ----- | ----- |
| **`gfx.sheet-73`** | `gfx.misc-items` |
| **`pal.spr.00`** | `pal.red-sprites` |

### Payloads

This subsection provides recommendations for specifying and documenting payloads so that both first-party and third-party developers stay in sync.

&#x2705; **DO** prefer the canonical byte representation of data when using `<hex>` payload elements.

For example, a SNES game target should supply palette colors as 16-bit words (4 characters).

&#x2139; **CONSIDER** allowing `file` as an alternative for every payload.

&#x2705; **DO** prefer uncompressed payloads, even when the target is compressed for the game.

A well-designed tool should always verify payload size. If payload data is uncompressed, the application that inserts the payload is responsible for handling compression. If compressed, the application that produces the payload is responsible for handling compression, but the inserting application must still decompress it to validate the uncompressed size.

&#x2705; **DO** document expected minimum, maximum, and/or exact sizes.

&#x2705; **DO** document sizes in multiple formats.

For example, if an image consists of 10 tiles that are 32 bytes each, clearly list 10 tiles and 320 bytes as the expected size.

&#x274C; **DO NOT** use base64 encoding.

Base64 is for text-only transmission of data. Use binary assets with a `file` element to insert such data.

&#x2705; **DO** provide clear instructions on how a payload should be inserted.

Document exact addresses and/or algorithms to locate where data exists. If a payload is inserted contiguously, state that explicitly. If a payload remaps binary data before insertion, enumerate every chunk's remapping or provide an algorithm that performs the remapping.

Use the `&map;` named entity (&map;) to document individual remappings. For example, the snippet below produces `1` &map; `2`.

```markdown
`1` &map; `2`
```

&#x2705; **DO** provide an exhaustive encoding map for text.

Document the mapping from every legal character to its encoded value. Include opcodes such as message terminators. If messages require pointers, provide an algorithm for calculating them.

&#x2705; **DO** create a standardized nomenclature for game-specific glyphs and text commands.

Choose an escape format such as `\backslashes` or `[brackets]` to allow human-typable characters and opcodes/operands.

&#x2139; **CONSIDER** reserving ROM space for extended data.

Provide a fallback for payloads that do not have a deterministic final size, such as those that need to be compressed before insertion.

## Tooling

&#x2705; **DO** preserve all metadata when modifying a package.

&#x2705; **DO** group strongly coupled concepts.

For example, a player sprite and player palette should be combined under a single `<group>` element.

&#x2705; **DO** provide tooling for converting legacy formats.

