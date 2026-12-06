# Historical firmware coverage metadata

These 23 observed address/mode bank descriptions moved byte-for-byte from the
engine's bios/firmware_banks directory. They retain historical capture identities
and root provenance; they contain no captured RAM or executable image.

The current shared Menu build does not consume those old RAM snapshots or require
their reconstruction. It loads the original firmware through the engine's host
bootstrap and executes it with the normal native CPU providers and counted
fallback. These files are retained as title-owned metadata, not build inputs.
