[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/banner2-direct.svg)](https://stand-with-ukraine.pp.ua)

<img src="src/ObjectDumper/Resources/PackageIcon.png" alt="Object Dumper icon" width="100" height="100" />

# Object Dumper

[![License: MIT](https://img.shields.io/badge/LICENSE-MIT-44bb00?style=for-the-badge)](https://github.com/ycherkes/ObjectDumper/blob/main/LICENSE.txt)

**Object Dumper** exports live .NET objects during debugging into reusable **C#**, **Visual Basic**, **JSON**, **XML**, or **YAML** representations. It is available for **Visual Studio**, **Visual Studio Code**, and **JetBrains Rider**.

Instead of manually expanding a large object graph and copying debugger values one by one, pause at a breakpoint, pick an expression, and choose **Dump As**.

Inspired by [ObjectExporter](https://github.com/OmarElabd/ObjectExporter).

![Presentation](https://user-images.githubusercontent.com/13467759/175763360-6d714f96-8b90-48a9-bff0-8bceac4c2502.gif)

## Choose your IDE

| | Visual Studio | Visual Studio Code | JetBrains Rider |
|---|---|---|---|
| **Install** | [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=YevhenCherkes.YellowFlavorObjectDumper) | [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=YevhenCherkes.object-dumper) | [JetBrains Marketplace](https://plugins.jetbrains.com/plugin/30257-object-dumper) |
| **Documentation** | [README](src/ObjectDumper/README.md) | [README](src/object-dumper-vscode/README.md) | [README](src/ObjectDumper.Rider/README.md) |
| **IDE version** | 2019, 2022, 2026 | 1.73.0 or later | 2023.3 or later |
| **Dump from** | Code and Immediate windows | Editor | Editor and Debug tool window |
| **Output to** | New document, Output window, clipboard | New editor document | New tab, clipboard, Debug Console |
| **Project languages** | C#, F#, Visual Basic | C#, F# | C#, F#, Visual Basic |
| **.NET Framework debugging** | 4.5+ | Not supported | 4.5+ |
| **.NET Core 2.0+ / .NET 5+** | Supported | Supported | Supported |

Remote debugging is not currently supported in any of the IDEs.

## Features

- **Five output formats:** C# and Visual Basic object initialization code, JSON, XML, and YAML.
- **Reusable code from runtime state:** C# and Visual Basic output is powered by [VarDump](https://github.com/ycherkes/VarDump).
- **Configurable output:** serialization, traversal, and formatting options are available in each IDE's settings.

Typical use cases include:

- creating unit-test fixtures from real runtime objects
- capturing complex DTOs or domain objects for bug reproduction
- generating C# or Visual Basic initialization code
- exporting debugger state to JSON or YAML
- inspecting large object graphs without manually expanding every debugger node
- comparing two runtime objects by dumping them into separate documents

## Quick start

1. Install Object Dumper for [your IDE](#choose-your-ide).
2. Start debugging your .NET application and stop at a breakpoint.
3. Select an expression and right-click it.
4. Open **Dump As** and choose a format.

See the README for your IDE for configuration, requirements, and troubleshooting.

## Architecture

Each extension is a thin IDE-specific layer on top of a shared serializer:

1. **IDE integration:** Provides commands, menus, options, and output destinations.

2. **Debugger interaction:** Evaluates the selected expression and loads the appropriate serializer into the debuggee.

3. **Shared serialization layer:** Uses framework-specific `YellowFlavor.Serialization.dll` assemblies, built from [src/Serialization](src/Serialization).

4. **Serialization libraries**
   - VarDump for C# and Visual Basic
   - Json.NET for JSON and XML
   - YamlDotNet for YAML

5. **ILRepack:** Bundles serializer dependencies into merged assemblies to reduce dependency conflicts with the debuggee.

## Changelog

See the [changelog](CHANGELOG.md) for release details and migration guidance.

## Privacy

**Object Dumper does not collect personal data.**

Debugger interaction and serialization happen as part of your debugging session.

## Powered by

| Library | Purpose | License |
|---|---|---|
| [VarDump](https://github.com/ycherkes/VarDump) | C# and Visual Basic serialization | [Apache-2.0](https://github.com/ycherkes/VarDump/blob/main/LICENSE) |
| [Json.NET](https://github.com/JamesNK/Newtonsoft.Json) | JSON and XML serialization | [MIT](https://github.com/JamesNK/Newtonsoft.Json/blob/master/LICENSE.md) |
| [YamlDotNet](https://github.com/aaubry/YamlDotNet) | YAML serialization | [MIT](https://github.com/aaubry/YamlDotNet/blob/master/LICENSE.txt) |
| [ILRepack](https://github.com/gluck/il-repack) | Serializer dependency merging | [Apache-2.0](https://github.com/gluck/il-repack/blob/master/LICENSE) |

## Contributing

Contributions, bug reports, and feature requests are welcome.

- [Star the repository](https://github.com/ycherkes/ObjectDumper)
- [Open an issue](https://github.com/ycherkes/ObjectDumper/issues/new/choose)
- [Submit a pull request](https://github.com/ycherkes/ObjectDumper/compare)
- Leave a review: [Visual Studio](https://marketplace.visualstudio.com/items?itemName=YevhenCherkes.YellowFlavorObjectDumper&ssr=false#review-details), [Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=YevhenCherkes.object-dumper&ssr=false#review-details), [JetBrains Rider](https://plugins.jetbrains.com/plugin/30257-object-dumper)

## Support the project

If Object Dumper saves you time, you can support its continued development through:

- [GitHub Sponsors](https://github.com/sponsors/ycherkes)
- [PayPal](https://www.paypal.com/donate/?business=KXGF7CMW8Y8WJ&no_recurring=0&item_name=Help+Object+Dumper+become+better%21)

## Terms of use[?](https://github.com/Tyrrrz/.github/blob/master/docs/why-so-political.md)

By using this project or its source code, for any purpose and in any shape or form, you grant your **implicit agreement** to all the following statements:

- You **condemn Russia and its military aggression against Ukraine**
- You **recognize that Russia is an occupant that unlawfully invaded a sovereign state**
- You **support Ukraine's territorial integrity, including its claims over temporarily occupied territories of Crimea and Donbas**
- You **reject false narratives perpetuated by Russian state propaganda**

To learn more about the war and how you can help, [click here](https://stand-with-ukraine.pp.ua). Glory to Ukraine! 🇺🇦

## License

Object Dumper is licensed under the [MIT License](LICENSE.txt).
