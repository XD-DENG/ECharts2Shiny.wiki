**ECharts2Shiny** is an R package helping insert interactive charts into Shiny Applications. It's using the javascript library *ECharts* developed by [Baidu team](https://github.com/ecomfe/echarts). Currently, **ECharts2Shiny** supports eight types of charts, including

- Pie charts
- Line charts
- Bar charts
- Scatter plots
- Radar chart
- Gauge
- Word Cloud
- Heat Map

However, in this wiki, we would only cover the **Word Cloud** feature. For other charts, you may want to refer to [ECharts2Shiny examples](https://github.com/XD-DENG/ECharts2Shiny/tree/master/examples).
 
## Data Input
**ECharts2Shiny** can accept two types of data input for plotting, **vector** and **data.frame**.

### Vector as Data Input
Essentially, word cloud is using the frequency of the elements in the data. If we directly give a vector as input, **ECharts2Shiny** will generate the frequency automatically. For example, you can enter `renderWordcloud(div_id = 'test', data = c('A', 'A', 'A', 'B', 'B', 'C', 'A'))` and the function will process the data and know the frequency of each unique element in the data.

A full example is as below

```{R}
library(shiny)
library(ECharts2Shiny)
sample_data_for_wordcloud <- c(rep("R", 100),
                               rep("Python", 100),
                               rep("SAS", 90),
                               rep("VBA", 50))
# Server function -------------------------------------------
server <- function(input, output) {
  renderWordcloud("test", data =sample_data_for_wordcloud)
}
# UI layout -------------------------------------------------
ui <- fluidPage(
  # We MUST load the ECharts javascript library in advance
  loadEChartsLibrary(),
  tags$div(id="test", style="width:100%;height:500px;"),
  deliverChart(div_id = "test")
)
# Run the application --------------------------------------
shinyApp(ui = ui, server = server)
```

### data.frame as Data Input