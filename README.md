# How to Select the Entire Stacking Series Segment in Blazor Chart

This sample demonstrates how to select an entire stacked column segment in Syncfusion [Blazor Chart](https://www.syncfusion.com/blazor-components/blazor-charts) by using cluster-based selection. When a user selects a stacked segment, all corresponding stacked series points within the same category are highlighted together, making it easier to compare grouped values across the stacking collection.

The implementation uses the chart selection feature with `SelectionMode="SelectionMode.Cluster"` and custom selection styling through the [`SelectionStyle`](https://help.syncfusion.com/cr/blazor/Syncfusion.Blazor.Charts.ChartSeries.html#Syncfusion_Blazor_Charts_ChartSeries_SelectionStyle) property. This approach improves data visualization and user interaction scenarios where category-level selection is preferred over individual point selection.

## Features

- **Stacking series segment selection** - Demonstrates how to select an entire stacking series segment in a Blazor Chart.
- **Interactive data selection** - Enables users to interact with stacked chart segments for better data exploration and analysis.
- **Group-based highlighting** - Highlights all related segments within a stacking series to improve visual identification.
- **Enhanced data analysis** - Helps users understand the contribution of individual stacked series across data points.
- **Selection customization** - Demonstrates configuring selection behavior, appearance, and highlighting styles.
- **Improved user experience** - Provides clear visual feedback when users select stacked chart segments.
- **Multi-series visualization** - Supports analysis of stacked data by emphasizing related series values across the chart.
- **Interactive Chart navigation** - Combines selection functionality with chart features such as tooltips, legends, and data labels.
- **Syncfusion Chart integration** - Showcases selection and highlighting capabilities available in the Syncfusion Blazor Chart component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`SelectingStackedSeries.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `SelectingStackedSeries.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Code example

```cshtml

@using Syncfusion.Blazor.Charts

<SfChart SelectionMode="SelectionMode.Cluster">
    <ChartPrimaryXAxis ValueType="Syncfusion.Blazor.Charts.ValueType.Category"></ChartPrimaryXAxis>
    
    <ChartSeriesCollection>
        <ChartSeries DataSource="@MedalDetails" XName="X" YName="YValue" Type="ChartSeriesType.StackingColumn" SelectionStyle="chartSelection">
        </ChartSeries>
        <ChartSeries DataSource="@MedalDetails" XName="X" YName="YValue1" Type="ChartSeriesType.StackingColumn" SelectionStyle="chartSelection">
        </ChartSeries>
    </ChartSeriesCollection>
</SfChart>

<style>
    .chartSelection {
        fill: red
    }     
</style>

@code {

    public class ChartData
    {
        public string X { get; set; }
        public double YValue { get; set; }
        public double YValue1 { get; set; }
    }

    public List<ChartData> MedalDetails = new List<ChartData>
    {
        new ChartData { X= "USA", YValue= 46, YValue1=56 },
        new ChartData { X= "GBR", YValue= 27, YValue1=17 },
        new ChartData { X= "CHN", YValue= 26, YValue1=36 },
        new ChartData { X= "UK", YValue= 56,  YValue1=16 },
        new ChartData { X= "AUS", YValue= 12, YValue1=46 },
        new ChartData { X= "IND", YValue= 26, YValue1=16 },
        new ChartData { X= "DEN", YValue= 26, YValue1=12 },
        new ChartData { X= "MEX", YValue= 34, YValue1=32},
    };    
}

```

The following screenshot illustrates the output of the above code snippet.

**Output:**


| **Before Selection**         | **After Selection**         |
|--------------------------|-------------------------|
| ![Before Selection](before-selection.png) | ![After Selection](after-selection.png) | 

## Conclusion

We hope you enjoyed learning how to select the entire stacking series segment in Blazor Chart Component.

You can refer to our [Blazor Chart feature tour](https://www.syncfusion.com/blazor-components/blazor-charts) page to know about its other groundbreaking feature representations and [documentation](https://help.syncfusion.com/chart-sdk/blazor/charts/getting-started), and how to quickly get started for configuration specifications. You can also explore our [Blazor Chart example](https://blazor.syncfusion.com/demos/chart/line?theme=fluent2) to understand how to create and manipulate data.

For current customers, you can check out our components from the [License and Downloads](https://www.syncfusion.com/sales/teamlicense) page. If you are new to Syncfusion, you can try our 30-day [free trial](https://www.syncfusion.com/downloads/blazor) to check out our other controls.

If you have any queries or require clarifications, please let us know in the comments section below. You can also contact us through our [support forums](https://www.syncfusion.com/forums), [support portal](https://support.syncfusion.com/create), or [feedback portal](https://www.syncfusion.com/feedback/blazor-components?control=charts). We are always happy to assist you!