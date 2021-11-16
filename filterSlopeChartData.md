```
// Filters the data out that doesnt exist twice
function filterSlopeChartData(plotChartData) {
  plotChartDataFiltered = [];
  plotChartData.forEach((dataElement) => {
    let count = 0;
    plotChartData.forEach((dataElement2) => {
      if (dataElement2.name === dataElement.name) count++;
    });
    if (count === 2) plotChartDataFiltered.push(dataElement);
  });
}
```
Dit loopt over elk element in de plotchartdata dat noem ik dataElement. Daarna loop ik in de eerste loop nog een keer over de plotChartData dat noem ik dataElement2. Ik check dan of dataElement en dataElement2 aan elkaar gelijk zijn. Als dat waar is dan gaat het count element 1 omhoog. Als het count element 2 bereikt betekent dat dat nummer of artiest dus 2 keer voorkomt in de data. Dus bij de wereld en bij het gekozen land. Dan wordt dat element dus in de plotChartDataFiltered gepushed.