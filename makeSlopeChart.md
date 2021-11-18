```
// This function makes the slope chart
export function makeSlopeChart(plotChartData, allOrLinks) {
  filterSlopeChartData(plotChartData);

  // The data that is used for the textelements
  const dataTextElements =
    allOrLinks === "links" ? plotChartDataFiltered : plotChartData;

  if (slopeChartSelf) slopeChartSelf.remove();
  slopeChartDiv.text("");

  if (plotChartData[51]) {
    plotSlopeChart(plotChartData, dataTextElements);
    slopeChartDiv.node().appendChild(slopeChartSelf);
  } else {
    slopeChartDiv.text(
      "This country either does not have any songs or does not exist in the API"
    );
  }

  addIdPerElement();
}
```

Eerst filter ik de data met [filterSlopeChartData](https://github.com/Daan-Zwarthoed/frontend-data/wiki/filterSlopeChartData) zodat ik alleen de data overhou van de nummers of artiesten die in het gekozen land EN de wereld in de top 50 staan. Daarna check ik of de gebruiker alle nummers of artiesten wil zien of alleen de gene die zoals ik hierboven zei in het gekozen land EN in de wereld in de top 50 staan. Daarna verwijder ik de vorige slopechart of error text als die er is. 

Daarna kijk ik of er wel meest bekende nummers of artiesten bekend zijn van het gekozen land. Als dat wel zo is dan maak ik de slopechart aan met [plotSlopeChart](https://github.com/Daan-Zwarthoed/frontend-data/wiki/plotSlopeChart) en append ik hem in de DOM. Als er geen nummers bekend zijn voor het gekozen land geef ik een error text weer.

Nadat de slopechart is aangemaakt voeg ik de id's toe van elk text en path element met [addIdPerElement](https://github.com/Daan-Zwarthoed/frontend-data/wiki/addIdPerElement)