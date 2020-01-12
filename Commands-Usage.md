# Commands Usage

| Command | Description |
| ------- | ----------- |
| **dumpmem!** | Dumps the whole 64MB physical memory map to `E:\DEVKIT\dxt\memdump.bin` |
| **pokemem! <addr> <value>** | Writes a specified DWORD (4 bytes) to the specified address. |
| **freezemem! <addr> <value>** | Same as pokemem, but instead continuously writes to the specified address forever. |
| **searchmem! equals/not-equals/less-than/greater-than <value>** | Performs a specific conditional search for memory values. |
| **searchmem! unknown** | Scans whole 64MB physical memory map. Can only specify if this is the first search being performed. |
| **searchmem! same/different/less/greater** | Performs an unknown conditional search for memory values. Can only specify _after_ the first search has been performed. |