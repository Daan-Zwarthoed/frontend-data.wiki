```
function addIdPerElement() {
  // This adds the name of every datapoint to their element and connecting line
  let indexNumber = -1;
  const slopeChartPaths = d3.selectAll(".slopeChart path")._groups[0];
  d3.selectAll("text").attr("id", (_, _1, slopeChartTexts) => {
    indexNumber++;
    // Loops through every line and text to check if their coordinates match.
    if (slopeChartTexts[indexNumber].y.baseVal[0]) {
      for (let index = 0; index < slopeChartPaths.length; index++) {
        if (slopeChartPaths[index].getAttribute("d").split(".")[1]) {
          if (
            slopeChartPaths[index]
              .getAttribute("d")
              .split(".")[1]
              .split(",")
              .includes(
                slopeChartTexts[indexNumber].y.baseVal[0].valueAsString
                  .split(".")[0]
                  .toString()
              )
          ) {
            // If the coordinates match up then the name of the song or artist gets added to the lines id
            slopeChartPaths[index].id = slopeChartTexts[
              indexNumber
            ].innerHTML.replaceAll(/[0-9 ? ! . ' ; & ( )]/g, "");
          }
        }
      }
    }
    // Add name of the song or artist to the id of the text
    return slopeChartTexts[indexNumber].innerHTML.replaceAll(
      /[0-9 ? ! . ' ; & ( )]/g,
      ""
    );
  });
}
```

Deze functie loopt door elk text element in de slopechart heen. Daarin gaat het voor elk path element kijken of de coordinaten van die path matchen met de coordinaten van het text element. Als dat zo is dan wordt de naam van dat text element de id van die path. Daarna wordt ook de id van het text element de tekst die erin staat