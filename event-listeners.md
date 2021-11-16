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