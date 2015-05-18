The save format specification is in NBT, Named Binary Tag. The library used is [NBT-Lib](https://github.com/Evil-Co/NBT-Lib). All tag names are in UpperCamelCase. Files are compressed with GZIP (java.util.zip.GZIPOutputStream).

The current version is **1**.

---

### Save Format Specification Version 1

World format

* TagCompound - World
  * TagInt - SaveFileFormat (usually 1 unless I change the specification)
  * TagInt - WorldWidth (in blocks)
  * TagInt - WorldHeight (in blocks)
  * TagLong - WorldSeed (RNG seed)
  * TagCompound - Chunks
    * TagCompound - Chunk_X,Y (where X and Y are the **chunk** coordinates)
      * (chunk adds its NBT data here, discussed below)
  * TagList - Entities
    * TagCompound - Entity
      * entity writes to this compound, discussed more below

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

---

Entity format

* TagCompound - Entity (the data written here is actually written by Entity except the EntityType tag)
  * TagString - EntityType (used to recreate the entity)
  * TagFloat - PosX
  * TagFloat - PosY
  * TagFloat - VeloX
  * TagFloat - VeloY
  * TagLong - UUID (64 bit UUID)
  * TagFloat - SizeX
  * TagFloat - SizeY
  * note: other data like the [coefficients or speed](https://github.com/chrislo27/ProjectMP/blob/7e1ccc57a3bb18cf3a92796aac3b1f40369ff931/core/src/projectmp/common/entity/Entity.java#L50-L57) aren't saved
  * sub-classes of Entity can write to this compound as well