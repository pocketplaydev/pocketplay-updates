# Changes to the emulators

Pocket Play uses changed versions of these two emulators. Each patch has all changes, against the commit named here. It applies with `git apply` in a copy of that source, and the project's own build instructions stay valid.

| Patch | Project and commit | What changes |
|---|---|---|
| [azahar.patch](azahar.patch) | [azahar-emu/azahar](https://github.com/azahar-emu/azahar) at `b354888d38e94d3d0df487ffa8be5759b1741ff4` (2127.1) | Two more options for building shaders in the background with Vulkan, and the driver's shader cache is saved while a game runs |
| [melonds-ds.patch](melonds-ds.patch) | [JesseTG/melonds-ds](https://github.com/JesseTG/melonds-ds) at `f394adbacb5722ee97c1b37c8064da9a25818310` (1.4.0) | Local wireless waits only for the players who are connected, in real time; games are read without a second copy in memory; small changes so that it builds with other compilers |

The patches have the same licence as the projects they belong to: GNU GPL version 3.
