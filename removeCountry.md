```
export function removeCountry(chosenCountry) {
  for (let i = 0; i < countries.features.length; i++) {
    if (countries.features[i].properties.name === chosenCountry) {
      countries.features.splice(i, 1);
    }
  }

  svg
    .selectAll("path")
    .data(countries.features)
    .attr("class", "country")
    .attr("id", ({ properties }) => {
      return properties.name;
    })
    .attr("d", pathGenerator);

  svg.selectAll("path").data(countries.features).exit().remove();
}
```

Dit verwijdert het gekozen land uit de landen array. Dan update hij de svg en verwijdert hij het land met `svg.selectAll("path").data(countries.features).exit().remove();`