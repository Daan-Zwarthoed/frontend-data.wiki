```
export function makeWorldMap() {
  d3.json(
    "https://cdn.jsdelivr.net/npm/world-atlas@2/countries-110m.json"
  ).then((data) => {
    countries = topojson.feature(data, data.objects.countries);
    svg
      .selectAll("path")
      .data(countries.features)
      .enter()
      .append("path")
      .attr("class", "country")
      .attr("id", ({ properties }) => {
        return properties.name;
      })
      .attr("d", pathGenerator);
  });
}
```

Dit haalt een json file op met alle landen en de hoe ze getekend moeten worden. Daarna wordt in de svg per land een path aangemaakt en wordt de id van dat land de naam van het land. Daarna worden de coordinaten aangemaakt doormiddel van pathGenerator