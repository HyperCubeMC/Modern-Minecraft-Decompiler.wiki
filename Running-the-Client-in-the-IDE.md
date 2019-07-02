## IntelliJ

1. Set src->main->java folder as sources root.

2. Create Java Application in run configuration, name it whatever you want.

3. Set the Main Class to "mcp.client.Start"

4. Set VM options to "-Xincgc -Xmx2048M -Xms2048M" (you can modify the ram if you want).

5. Set "Working directory" to a new folder for Minecraft to run, preferably in the root of the project named "runclient" (also if you want to copy Minecraft assets to this folder, do it, this will fix the no sound problem)

6. Set "Use classpath of module" to "Modern-Minecraft-Decompiler.main"

7. Click OK
