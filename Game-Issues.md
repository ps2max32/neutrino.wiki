# IOP Buffer Overrun

Some games allocate dynamic memory (`AllocSysMemory`) on the IOP, but write past the end of the requested buffer.

When using the official method to boot such games, the memory layout will always be the same, and the buffer overrun will always overwrite the same memory area. Resulting in defined behaviour. When this memory area does not contain data crucial to the game, there is no issue. The game developers who tested these games will not have noticed these buffer overrun issue.

When using a different boot method however the memory layout is different. Depending on many factors, the overrun can cause issues that seem random. Each seamingly unrelated commit can cause these bugs to cause issues, or not.

## Neutrino Fix 1
Try to replicate the memory layout of the official boot method. After an IOP reboot the memory layout should not contain 'gaps'. Becouse small memory allocations by the game can be allocated into those gaps. The offset at which modules are loaded will still be different, but all allocation will be placed in the same order. This will not fix the issue completely, but it will cause the issue to behave the same as on the original boot method. No compatibility mode is needed.

Games fixed:
- Splashdown

## Neutrino Fix 2
For some games the above fix is not enough. A new module is created (patch_membo.irx) that makes **all** dynamic memory allocation 256b larger. Obviously this will cost extra IOP RAM on games using it. A new compatibility mode has been added that loads the new module: `-gc=7` "7: IOP: Fix game buffer overrun".

Games fixed:
- Donkey Xote
- Disney's Treasure Planet
