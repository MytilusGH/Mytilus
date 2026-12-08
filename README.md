# Mytilus for Grasshopper

**by ElMagico23**

*Flex your mussel and shape your shell.*

**[Read the user manual](https://mytilusgh.github.io/manual/)**

Mytilus is a free plugin for Grasshopper in Rhino 8 for Windows. It brings AI into your definition without leaving Grasshopper: it writes script components on your canvas, explains and tidies what you have built, and turns the steps you keep repeating into components of your own. Next to it sit geometry and canvas tools for the gaps Grasshopper leaves open. The AI runs on your own Anthropic API key; the other tools need none.

![GraphMapper+ in action](docs/graphmapper.gif)

![Mesh Brush Live in action](docs/meshbrush.gif)

![Mesh Edge Blend in action](docs/edgeblend.gif)

![SubD Envelope Seed and SubD Fit Optimizer in action](docs/subdfit.gif)

![Athena in action](docs/athena.gif)

**Coming 9 December 2026.** Rhino 8 for Windows.

## Requirements

Rhino 8 for Windows.

## What is inside

**Tools you can use right away (no key needed)**

- **GraphMapper+**: a custom graph mapper with presets, editable points and falloff.
- **Mesh Brush Live**: pull, push and smooth a mesh with a brush, live in the viewport.
- **Mesh Edge Blend**: pull the naked edge of one mesh onto another, with a soft falloff and picked points you can tune.
- **Cage Optimizer**: evens out the control cage of a SubD (edge lengths, squarer quads) without changing the shape.
- **SubD Fit Optimizer**: moves the control vertices of a SubD so its limit surface hugs a target mesh, keeping the cage clean.
- **Ariadne**: finds the Rhino objects referenced by the selected components, even hidden or locked ones.

Plus more mesh, tree, SubD and canvas tools in the Mytilus tabs.

**AI components (bring your own Anthropic API key)**

- **Athena**: groups, names and explains your definition, tidies the layout, cleans up duplicates and diagnoses errors.
- **Circe**: finds blocks of components worth turning into C# components and helps you turn them into one.
- **Poseidon**: a chat that creates and edits C# script components right on your canvas.
- **Tiresias**: learns your habits from your own definitions and suggests the next component.
- **Iris**: suggests canvas colour palettes from a text or an image (the AI is optional, it also works offline).
- **Cerberus**: keeps your API key, so you paste it once.

## Install

**Package Manager** (once published): in Rhino run `_PackageManager`, search for `mytilus`, install, restart Rhino.

**Manual**: download the zip from [Releases](../../releases). Right-click the zip, Properties, tick **Unblock**, OK. Unzip it into the Grasshopper components folder (in Grasshopper: File > Special Folders > Components Folder) and restart Rhino.

**Uninstall**: if you use Canvas Skin, set Apply to False or press RestoreClassic first, so the canvas goes back to the classic colours. If you forgot, reinstall Mytilus, do it, then uninstall again.

## AI components, your key and your data

- You pay Anthropic directly for what you use. Create a key at console.anthropic.com and paste it once in **Cerberus**. The key is sent only to api.anthropic.com, and there is no server in between.
- Nothing is sent until you press **Run** or **Generate**, or send a message. Athena and Circe show the exact text in their **Payload** output before you press Run; Poseidon shows it in the **Log** tab.
- **Anonymize** (on by default in Athena, Circe and Poseidon) keeps your nicknames, group names and the names of your own scripts and clusters out of what is sent.
- **Script code:** Athena sends the code of a script component only in Diagnose mode, and only for scripts that have errors or warnings (up to 6000 characters each). Turn **SendValues** off to keep it out; Anonymize does not hide it. Poseidon always sends the code of the script you are editing, because that is what it edits; with Anonymize on (a checkbox in its window) the name, nickname and tooltip of that script are kept out. Sample input values are sent only if you tick **Send sample values**.
- Tiresias sends what you type in your request and the names of installed components and plugins (with their port names when you ask about a selected component), never the names of your own scripts or clusters.
- Iris sends your mood text and, if you provide one, the image, and only when you press **Generate** with an AI model selected. By default it works offline.

## About

I'm Nico, a computational designer and architect by training, based in Portland. By night, ElMagico creates Mytilus. More on my [profile](https://github.com/ElMagico23).

[LinkedIn](https://www.linkedin.com/in/nico-dambrosio) | [ICD Stuttgart](https://www.icd.uni-stuttgart.de/team/Dambrosio/)

## Credits

Sound effects and music from Pixabay, used under the Pixabay Content License:
- Universfield: "Man Scream", "Man Scream 04", "Man Fear Scream"
- PaulYudin: "Epic - Epic Music"
- JesusChristIsGod: "Army of Soldiers Battle Cry"

## License

Free to use, including in commercial work. Please do not resell or redistribute it. See [LICENSE.txt](LICENSE.txt) for the full text.
