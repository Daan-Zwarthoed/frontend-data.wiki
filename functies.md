```
async function getAllTheData() {
  let fetches = [
    getPopularArtistsWorld(),
    getPopularTracksWorld(),
    getPopularArtistsCountry(country),
    getPopularTracksCountry(country),
  ];

  await Promise.all(fetches).then((data) => {
    popularArtistsWorld = data[0];
    popularTracksWorld = data[1];
    popularArtistsCountry = data[2];
    popularTracksCountry = data[3];
  });
}
```

Dit is functie om alle data op te hallen. Ik gebruik hiervoor Promise.all() om alle data tegelijk op te halen, maar wel te zorgen dat er wordt gewacht tot alle data is opgehaald.

```
function activateMakeSlopeChart() {
  if (artistsOrTracks === "tracks")
    makeSlopeChart(
      [...popularTracksCountry, ...popularTracksWorld],
      allOrLinks
    );
  if (artistsOrTracks === "artists")
    makeSlopeChart(
      [...popularArtistsCountry, ...popularArtistsWorld],
      allOrLinks
    );
}
```

Dit is de functie die ik call om de slope chart aan te maken. Het kijkt eerst of je een slopechart met artiesten wilt of nummers. Daarna stuurt hij de goede data mee om de [slope chart te maken](https://github.com/Daan-Zwarthoed/frontend-data/wiki/makeSlopeChart).

```
async function onStart() {
  makeWorldMap();
  await getAllTheData();
  activateMakeSlopeChart();
}

onStart();
```
Zodra de javascript wordt geladen call ik de functie onStart(). Die activeert [makeWorldMap](https://github.com/Daan-Zwarthoed/frontend-data/wiki/makeWorldMap), getAllTheData hierbovenin en activateMakeSlopeChart hierboven