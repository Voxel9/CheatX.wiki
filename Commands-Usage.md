# Commands Usage

| Command | Description |
| ------- | ----------- |
| **dumpmem!** | Dumps the whole 64MB physical memory map to `E:\DEVKIT\dxt\memdump.bin` |
| **pokemem!** _addr value_ | Writes a specified DWORD (4 bytes) to the specified address. |
| **freezemem!** _addr value_ | Same as pokemem, but instead continuously writes to the specified address forever. |
| **startsearch!** _equals/not-equals/less-than/greater-than/unknown value_ | Begins a conditional or unknown search for memory values. |
| **contsearch!** _equals/not-equals/same/different/less-than/greater-than/less/greater value_ | Continues a search for memory values. Can only be used after `startsearch!` has been used. |
| **clearsearch!** | Deletes all current memory searches. Executing `startsearch!` has the same effect.