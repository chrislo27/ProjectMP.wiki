The save format specification is in NBT, Named Binary Tag. The library used is [NBT-Lib](https://github.com/Evil-Co/NBT-Lib).

---

World format

* TagCompound - World
  * TagInt - SaveFileFormat (usually 1 unless I change the specification)
  * TagInt - WorldWidth (in blocks)
  * TagInt - WorldHeight (in blocks)
  * TagLong - WorldSeed (RNG seed)
  * TagList - Chunks
    * TagCompound - Chunk_X,Y (where X and Y are the **chunk** coordinates)
      * (chunk adds its NBT data here, discussed below)
  * TagList - Entities
    * TO-DO

---

Chunk format

* TagCompound - Chunk_X,Y (made in world format)
  * TagIntArray - Location (chunk X, chunkY)
  * TagIntArray - Blocks (goes Y-down then X-right IN THAT ORDER)
  * TagByteArray - Metadata (same order as Blocks)
  * TagCompound - TileEntities
    * TagCompound - TileEntity_X,Y (where X and Y are the location in the CHUNK, not world)
      * TagByteArray - Location (X, Y in the CHUNK)
      * TagString - Type (used to recreate using reflection)
      * other things may be here as the tile entity writes to this compound