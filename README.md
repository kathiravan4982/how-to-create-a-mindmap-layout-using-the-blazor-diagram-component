# How to Create a Mind Map Layout Using the Blazor Diagram Component

## Project Overview
This sample demonstrates how to create a mind map layout using the Syncfusion [Blazor Diagram](https://www.syncfusion.com/blazor-components/blazor-diagram) component. The application binds hierarchical data to the diagram, arranges the nodes in a mind map layout, and customizes the appearance of the nodes and connectors.

## Features
- Uses the Syncfusion Blazor `SfDiagramComponent` to display the mind map.
- Binds the hierarchical `MindmapDetails` collection through `DataSourceSettings` by mapping the `Id` and `ParentId` fields.
- Applies the mind map layout by setting the `Layout` type to `LayoutType.MindMap`.
- Aligns the layout using the `HorizontalSpacing`, `VerticalSpacing`, and `LayoutMargin` properties.
- Customizes each node in the `NodeCreating` event with annotations, size, shape, style, and expand and collapse icons.
- Customizes each connector in the `ConnectorCreating` event with a Bezier segment type and a stroke color based on the branch.
- Places the nodes on the left or right of the root node using the `BranchType` values of the data.

## Prerequisites
Ensure the following requirements are met before running this project:
- [Visual Studio 2022](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/download)
- [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later

## Installation

### Clone the Repository
Clone the repository and navigate to the project directory:
```bash
git clone https://github.com/SyncfusionExamples/how-to-create-a-mindmap-layout-using-the-blazor-diagram-component.git
```
### Run the Application
**Visual Studio 2022**

1. Open the cloned repository folder.
2. Open the project file:

   `BlazorApp_MindMapLayout.csproj`

3. Restore the NuGet packages by rebuilding the project.
4. Set the startup project to:

   `BlazorApp_MindMapLayout`

5. Build the project.
6. Run the application using `Ctrl+F5`.
7. Open the application URL displayed by Visual Studio after launch.
8. Verify that the mind map layout is displayed in the Blazor Diagram component.

**Visual Studio Code**

1. Open the cloned repository folder in Visual Studio Code.
2. Open the integrated terminal.
3. Navigate to the project directory:

```bash
cd how-to-create-a-mindmap-layout-using-the-blazor-diagram-component
```

4. Restore the NuGet packages:

```bash
dotnet restore
```

5. Run the project:

```bash
dotnet run
```

6. Open the local URL displayed in the terminal after the application starts.
7. Verify that the mind map layout is displayed in the Blazor Diagram component.

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- Official documentation: [Blazor Diagram mind map layout documentation](https://blazor.syncfusion.com/documentation/diagram/layout/mind-map)
- Online example: [Blazor Diagram mind map demo](https://blazor.syncfusion.com/demos/diagramcomponent/mindmap?theme=fluent)

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
