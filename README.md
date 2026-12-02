# Export Blazor TreeGrid to Excel with complete customization

A quick-start Blazor WebAssembly application (.NET 10) that shows how to export the Syncfusion [Blazor TreeGrid](https://www.syncfusion.com/blazor-components/blazor-tree-grid) to Excel and CSV. It also includes code to customize the file name, theme, header, and footer of the exported Excel document.

## Features

* Excel export support using the built-in TreeGrid export functionality.
* Customizing the exported Excel file name.
* Applying custom themes and styles to the exported workbook.
* Adding custom header/footer content to the exported Excel document.
* Exporting hierarchical TreeGrid data while preserving its structure.
* Triggering Excel export through the TreeGrid toolbar.
* Configuring export settings using `ExcelExportProperties`.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`TreeGridExcelExportSample.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `TreeGridExcelExportSample.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## References

* **Documentation**: https://help.syncfusion.com/grid-sdk/blazor/tree-grid/excel-export#to-customize-excel-export
* **Online example**: https://blazor.syncfusion.com/demos/tree-grid/exporting?theme=fluent2

## Support and feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.