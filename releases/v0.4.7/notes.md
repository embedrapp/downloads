## What’s New

- Many more files open right in the editor: KiCad symbols, footprints and library tables, Gerber and drill files, DXF, G-code, OpenSCAD, waveforms (VCD and FST), SPICE and Touchstone results, CSV plots, diagrams, firmware images, ZIP archives and more.
- The BOM now holds every part of your project, not just the ones on the board. Add mechanical and off-board parts, see thumbnails, and export quantities for the number of units you are building.
- If a newer version of your board was saved while you were editing it, Embedr now asks which one to keep and saves the other as a copy.
- The agent can place parts on any KiCad board, even one that wasn't made in Embedr, and measures the result after each move. Projects with only a KiCad board can now be checked too.
- Schematics group related circuits together, and text is sized to fit the space around it.
- Flashing a board no longer fails because the serial monitor is open. Embedr frees the port, then reconnects the monitor.
- Threads and Files have their own panels that adapt to the size of your window. You can search chat titles across all your projects, and drop in a ZIP to unpack it.
- Web links in chat, files and the terminal open in Embedr's own Browser. Hold Cmd or Ctrl to use your default browser.
- Datasheets you upload stay private to your account and project, and the agent can read them while they are still being processed.
- Links to projects you share publicly show a name, a description and a picture of the design in apps like Slack and iMessage.
- Claude Opus 5.6 and Sonnet 5.6 are available on Hobby and Pro, and long Claude replies are cut off less often.
- Choose where Embedr keeps its data in Settings → General, so it can live on another drive. Windows updates need less free space on your system drive, and stop before changing anything if there isn't enough.
- When the Free plan limit stops the agent, it lists the files it changed and any checks that still fail.
- Fixes for ESP32 Bluetooth builds, commands waiting behind long builds, high memory use from Git in large projects, and clearer messages when a PCBWay quote or a package download fails.
