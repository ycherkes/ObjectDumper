# Object Dumper for Visual Studio

[![VS Marketplace](https://vsmarketplacebadges.dev/version-short/YevhenCherkes.YellowFlavorObjectDumper.svg?label=VS%20Marketplace&style=for-the-badge)](https://marketplace.visualstudio.com/items?itemName=YevhenCherkes.YellowFlavorObjectDumper)
[![VS Installs](https://vsmarketplacebadges.dev/installs-short/YevhenCherkes.YellowFlavorObjectDumper.svg?label=VS%20Installs&style=for-the-badge)](https://marketplace.visualstudio.com/items?itemName=YevhenCherkes.YellowFlavorObjectDumper)
[![License: MIT](https://img.shields.io/badge/LICENSE-MIT-44bb00?style=for-the-badge)](https://github.com/ycherkes/ObjectDumper/blob/main/LICENSE.txt)

[![Made in Ukraine](https://img.shields.io/badge/made_in-ukraine-ffd700.png?labelColor=0057b7&style=for-the-badge)](https://stand-with-ukraine.pp.ua)

**Object Dumper** is a Visual Studio extension for exporting live .NET objects during debugging into reusable **C#**, **Visual Basic**, **JSON**, **XML**, or **YAML** representations.

Instead of manually expanding a large object graph and copying debugger values one by one, pause at a breakpoint, select an expression in the **Code** or **Immediate** window, choose **Dump As**, and Object Dumper sends the generated result to a new document, the Object Dumper output pane, or the clipboard.

Object Dumper is also available for [Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=YevhenCherkes.object-dumper) and [JetBrains Rider](https://plugins.jetbrains.com/plugin/30257-object-dumper). See the [project page](https://github.com/ycherkes/ObjectDumper#choose-your-ide) for a comparison.

Inspired by [ObjectExporter](https://github.com/OmarElabd/ObjectExporter).

![Presentation](https://user-images.githubusercontent.com/13467759/175763360-6d714f96-8b90-48a9-bff0-8bceac4c2502.gif)

## Features

### Dump debugger objects in multiple formats

- C# object initialization code
- Visual Basic object initialization code
- JSON
- XML
- YAML

### Generate reusable code from runtime state

C# and Visual Basic output is powered by [VarDump](https://github.com/ycherkes/VarDump). See the [VarDump documentation](https://github.com/ycherkes/VarDump#readme) for supported formatting and traversal options.

Typical use cases include:

- creating unit-test fixtures from real runtime objects
- capturing complex DTOs or domain objects for bug reproduction
- generating C# or Visual Basic initialization code
- exporting debugger state to JSON or YAML
- inspecting large object graphs without manually expanding every debugger node
- comparing two runtime objects by dumping them into separate documents and using Visual Studio's file comparison tools

### Multiple output destinations

Use **Dump To** to choose where generated content is written:

- **New Document**
- **Output Window → Object Dumper**
- **Clipboard**

Serialization, traversal, formatting, and output behavior can be configured under **Tools → Options → Object Dumper**.

## Installation

Install Object Dumper from the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=YevhenCherkes.YellowFlavorObjectDumper).

After installation, restart Visual Studio if prompted.

## Usage

1. Start debugging your .NET application.
2. Stop at a breakpoint.
3. Select an expression in the **Code** window, or enter/select an expression in the **Immediate** window.
4. Right-click and open **Dump As**.
5. Choose C#, Visual Basic, JSON, XML, or YAML.
6. The generated output is sent to the destination configured by **Dump To**.

## Configuration

Configure dump behavior under:

**Tools → Options → Object Dumper**

![Object Dumper options page](https://github.com/ycherkes/ObjectDumper/assets/13467759/a26e322f-cb29-4daa-a8d2-96f9df57af1b)

### Common defaults

| Option | Default |
|---|---|
| Max Depth | `25` |
| Operation Timeout | `10 seconds` |
| Dump To | `New Document` |

C# and Visual Basic settings correspond to VarDump options. Refer to the [VarDump documentation](https://github.com/ycherkes/VarDump#readme) for their behavior.

## Quick tip: compare two dumped objects

Visual Studio can be used to compare two dumped object documents:

1. Enable **Show Miscellaneous Files in Solution Explorer**.
2. Dump both objects to separate documents.
3. In Visual Studio 17.7 or later, select both files under **Miscellaneous Files**, right-click, and use the built-in comparison command.
4. On older versions, install a diff extension such as [Heku.VsDiff](https://marketplace.visualstudio.com/items?itemName=Heku.VsDiff2022).

![Show Miscellaneous Files](https://github.com/ycherkes/ObjectDumper/assets/13467759/2cd2d786-1e30-4425-83ab-664277068ad6)

![Compare Selected Files](https://user-images.githubusercontent.com/13467759/173349566-518f89e1-9d21-4ab6-a4e1-da2dc86e3a78.png)

## Requirements

Supported Visual Studio versions: 2019, 2022, 2026

Supported project languages:

- C#
- F#
- Visual Basic

Supported serializer targets include:

- .NET Framework 4.5+
- .NET Standard 2.0+
- .NET Core 2.0+
- .NET 5+

Local debugging only.

## Known limitations and troubleshooting

### Optimized code / Release builds

When debugging optimized code, external DLLs, or some NuGet package code, Visual Studio may report errors such as:

```text
Cannot evaluate expression because the code of the current method is optimized
```

or:

```text
error CS0103: The name 'YellowFlavor' does not exist in the current context
```

Use a Debug build when possible.

Alternatively enable:

**Tools → Options → Debugging → General → Suppress JIT optimization on module load**

See the [Visual Studio documentation](https://learn.microsoft.com/en-us/visualstudio/debugger/jit-optimization-and-debugging?view=vs-2022#the-suppress-jit-optimization-on-module-load-managed-only-option).

### Remote debugging

Remote debugging is not currently supported.

### Encoding issues

If generated documents contain encoding-related issues, enable:

**Tools → Options → Environment → Documents → Save documents as Unicode when data cannot be saved in codepage**

### UWP applications

UWP does not support `Assembly.LoadFrom`, which prevents Object Dumper from injecting the serializer assembly automatically.

A workaround is to reference the .NET Standard 2.0 version of the [Serialization library](https://github.com/ycherkes/ObjectDumper/tree/main/src/Serialization) directly and preload it:

```csharp
YellowFlavor.Serialization.ObjectSerializer.WarmUp();
```

See the [UWP sample](https://github.com/ycherkes/ObjectDumper/blob/main/samples/uwp/TestUwp/App.xaml.cs).

### IIS-hosted ASP.NET MVC

When debugging an IIS-hosted ASP.NET MVC backend, the debugger process may require additional filesystem access.

Grant **YourComputerName\IIS_IUSRS**:

- **Read/Write** access to `%userprofile%\AppData\Local\Temp`
- **Read** access to `%userprofile%\AppData\Local\Microsoft\VisualStudio`

Otherwise Object Dumper may fail with `UnauthorizedAccessException`.

See [issue #90](https://github.com/ycherkes/ObjectDumper/issues/90).

## Changelog

See the [project changelog](https://github.com/ycherkes/ObjectDumper/blob/main/CHANGELOG.md) for release details and migration guidance.

## Privacy

**Object Dumper does not collect personal data.**

Debugger interaction and serialization happen locally as part of your Visual Studio debugging session.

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
- [Review the Visual Studio extension](https://marketplace.visualstudio.com/items?itemName=YevhenCherkes.YellowFlavorObjectDumper&ssr=false#review-details)

## Support the project

If Object Dumper saves you time, you can support its continued development through:

- [GitHub Sponsors](https://github.com/sponsors/ycherkes)
- [PayPal](https://www.paypal.com/donate/?business=KXGF7CMW8Y8WJ&no_recurring=0&item_name=Help+Object+Dumper+become+better%21)

## License

Object Dumper is licensed under the [MIT License](https://github.com/ycherkes/ObjectDumper/blob/main/LICENSE.txt).
