```
function plotSlopeChart(plotChartData, dataTextElements) {
  // This returns an svg element that has all the data in it
  slopeChartSelf = Plot.plot({
    x: {
      type: "point",
      axis: "top",
      label: `${plotChartData[0].country} - world`,
    },
    y: { axis: null, inset: -15, reverse: true },
    marks: [
      // Makes the lines
      Plot.line(plotChartDataFiltered, {
        x: "country",
        y: "position",
        z: "name",
        strokeWidth: 1.5,
      }),
      // Makes the text on the left
      Plot.text(
        dataTextElements,
        Plot.selectFirst({
          x: "country",
          y: "position",
          z: "name",
          text: (d) => {
            if (d.country === dataTextElements[0].country)
              return `${d.name} ${d.position}`;
          },
          textAnchor: "end",
          dx: -2,
        })
      ),
      // Makes the text on the right
      Plot.text(
        dataTextElements,
        Plot.selectLast({
          x: "country",
          y: "position",
          z: "name",
          text: (d) => {
            if (d.country !== dataTextElements[0].country)
              return `${d.name} ${d.position}`;
          },
          textAnchor: "start",
          dx: 2,
        })
      ),
    ],
  });
}
```

Deze functie maakt een svg element aan met daarin de slopechart. 

```
x: {
      type: "point",
      axis: "top",
      label: `${plotChartData[0].country} - world`,
    },
```
eerst maak ik met dit gedeelte de titel aan van de slope chart. 

```
y: { axis: null, inset: -15, reverse: true },
```

Daarna maak ik met dit de y axis aan. Met of je hem wil zien. de ruimte tussen elk datapunt en in welke volgorde de plotchart staat.

```
marks: [
      // Makes the lines
      Plot.line(plotChartDataFiltered, {
        x: "country",
        y: "position",
        z: "name",
        strokeWidth: 1.5,
      }),
    ],
```
Met dit gedeelte maak ik de lijnen aan met coordinaten gebasseerd op of het een land of de wereld is, de in de ranglijst en de naam van het nummer.
```
marks: [
      // Makes the text on the left
      Plot.text(
        dataTextElements,
        Plot.selectFirst({
          x: "country",
          y: "position",
          z: "name",
          text: (d) => {
            if (d.country === dataTextElements[0].country)
              return `${d.name} ${d.position}`;
          },
          textAnchor: "end",
          dx: -2,
        })
      ),
      // Makes the text on the right
      Plot.text(
        dataTextElements,
        Plot.selectLast({
          x: "country",
          y: "position",
          z: "name",
          text: (d) => {
            if (d.country !== dataTextElements[0].country)
              return `${d.name} ${d.position}`;
          },
          textAnchor: "start",
          dx: 2,
        })
      ),
    ],
```

De text elementen zijn grotendeels hetzelfde. Alleen het gedeelte of je text meegeeft ja of nee. Wat deze functie doet is dat het links en rechts een y-axis aanmaakt. Maar minder handig is dat het de text aan beide kanten van die y-axis neerzet zoals je in de foto hieronder kan zien.
![concept](https://github.com/Daan-Zwarthoed/frontend-data/blob/main/images/plotChartBugBeforeFix.jpg)

De if check die ik daarin schrijf zorgt er dus voor dat het er zo uit komt te zien

![concept](https://github.com/Daan-Zwarthoed/frontend-data/blob/main/images/plotChartBugAfterFix.jpg)

daarnaast kan je met textAnchor zelf bepalen waar de text moet staan en met dx hoever naar binnen of naar buiten de text moet staan

