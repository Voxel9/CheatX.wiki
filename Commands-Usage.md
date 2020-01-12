# Commands Usage

| Command | Description |
| ------- | ----------- |
| **dumpmem!** | Dumps the whole 64MB physical memory map to `E:\DEVKIT\dxt\memdump.bin` |
| **pokemem!** _addr value_ | Writes a specified DWORD (4 bytes) to the specified address. |
| **freezemem!** _addr value_ | Same as pokemem, but instead continuously writes to the specified address forever. |
| **searchmem!** _equals/not-equals/less-than/greater-than value_ | Performs a specific conditional search for memory values. |
| **searchmem!** _unknown_ | Scans whole 64MB physical memory map. Can only specify if this is the first search being performed. |
| **searchmem!** _same/different/less/greater_ | Performs an unknown conditional search for memory values based on previous scan results. Can only specify _after_ the first search has been performed. |