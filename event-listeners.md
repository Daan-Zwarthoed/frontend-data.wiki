```
// When you click on a country it changes the country and loads new data
worldMapSvg.on("click", async function (event) {
  country = event.target.id;
  if (removeCountriesCheckbox.node().checked) removeCountry(country);
  await getAllTheData();
  activateMakeSlopeChart();
});
```
Dit verandert het land naar het land waar je op hebt geklikt, daarna als je de checkbox voor het land weghalen aan hebt staan verwijdert hij het land met [removeCountry](https://github.com/Daan-Zwarthoed/frontend-data/wiki/removeCountry) daarna haalt het alle data op met het nieuwe land met getAllTheData en activateMakeSlopeChart waar je [hier](https://github.com/Daan-Zwarthoed/frontend-data/wiki/functies) meer over kan lezen.

```
// tracks or artist checkbox
tracksOrArtistsCheckbox.on("click", function (event) {
  artistsOrTracks = event.target.checked ? "artists" : "tracks";
  activateMakeSlopeChart();
});

// all or links checkbox
allOrLinksCheckbox.on("click", function (event) {
  allOrLinks = event.target.checked ? "links" : "all";
  activateMakeSlopeChart();
});
```

Dit zijn de listeners voor de checkboxes. Ze veranderen de variabele die bij hun checkbox hoort en rerenderen dan de slopechart

```
// Shows the name of every country if you hover over it
worldMapSvg.on("mouseover", function (event) {
  if (event.target.classList[0] === "country")
    countryTextArea.text(event.target.id);
});
```
Dit is de hover voor elk land. Als je op een land hovert krijgt de countryTextArea de naam van het land.

```
// This changes the color of the text and respective line and text on other side to blue on hover
slopeChartDiv.on("mouseover", function (event) {
  d3.selectAll(".slopeChart text").style("fill", "black");
  d3.selectAll(".slopeChart path").style("stroke", "black");

  if (event.target.id) {
    d3.selectAll(`.slopeChart text#${event.target.id}`).style("fill", "blue");
    d3.selectAll(`.slopeChart path#${event.target.id}`).style("stroke", "blue");
  }
});
```
Dit zorgt ervoor dat alle text elementen en lijnen die bij elkaar horen blauw worden als je erover hovert. Dit doe ik door ze eerst een id te geven met [addIdPerElement](https://github.com/Daan-Zwarthoed/frontend-data/wiki/addIdPerElement). En dan met d3.selectAll alle elementen met dat id te pakken.