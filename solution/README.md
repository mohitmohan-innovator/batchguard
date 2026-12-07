# Solution

| File | Use |
|---|---|
| `BatchGuard_managed.zip` | Import into a test or production environment. Also attached to the v1.0 release |
| `BatchGuard_unmanaged.zip` | Import into a development environment to change the build |
| `src/` | The unmanaged solution unpacked with `pac solution unpack`, so every component can be read and diffed |

Export from the Dev environment:

```powershell
pac solution export --name BatchGuard --path .\solution\BatchGuard_unmanaged.zip --managed false
pac solution export --name BatchGuard --path .\solution\BatchGuard_managed.zip --managed true
pac solution unpack --zipfile .\solution\BatchGuard_unmanaged.zip --folder .\solution\src --packagetype Unmanaged
```

The solution contains the five agents, their topics, the agent flow, the four Dataverse tables, the environment variables and the connection references. It contains no connections, credentials or data rows.
