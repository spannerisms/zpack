# ZPack

This repository hosts the specification and schema for the ZPack file format. The name comes from ZIP/Zelda + Package. **[The formal specification is provided here](SPECIFICATION.md)**.

This file format was created out of necessity by the Zelda 3 Randomizer development team to facilitate packaged changes to arbitrary games or hacks.

The major selling point of ZPack is that it gives developers control over patching while also giving end users power over customization. To use one of the primary problems it intends to solve as an example: it would be useful to give randomizer players the ability to upload files for custom graphics. Handling an arbitrary number of uploads is undesirable for both the user and the developer. Allowing IPS or BPS patching opens the door for unwanted changes that compromise the integrity of the generated game. ZPack addresses each of these issues by collecting every file together and declaring them as individual payload requests.

Currently, this is not a complete format by design. Target keys are intentionally omitted so that this specification may serve as a template for any project that wants to borrow the same structure with custom targets.

> [!IMPORTANT]
> This format is still in the drafting phase.

## For developers

- See [manifest.example.xml](examples/manifest.example.xml) for an example manifest file
- See [schema](schema) for versioned schema files
