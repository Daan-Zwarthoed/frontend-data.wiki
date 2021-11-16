```
// Fetches the most popular artists of a country
export function getPopularArtistsCountry(country) {
  country = correctCountryName(country);
  return axios
    .request(
      `http://ws.audioscrobbler.com/2.0/?method=geo.gettopartists&country=${country}&limit=50&api_key=424df88f98fb9a993131121f6457c381&format=json`
    )
    .then(function (response) {
      return cleanDataArray(response.data.topartists.artist, country);
    })
    .catch(function (error) {
      console.error(error);
      return [];
    });
}
```
Dit haalt de artiesten op voor een land. Eerst kijkt of het land de goede naam heeft met [correctCountryName](https://github.com/Daan-Zwarthoed/frontend-data/wiki/correctCountryName) daarna haalt het de data uit last.fm api. Waarbij ik een land, limit en api_key meestuur. Daarna krijg ik de data terug die ik opschoon met [cleanDataArray](https://github.com/Daan-Zwarthoed/frontend-data/wiki/cleanDataArray) en dan return ik de data.

```
// Fetches the most popular artists of the world
export function getPopularArtistsWorld() {
  return axios
    .request(
      `http://ws.audioscrobbler.com/2.0/?method=chart.gettopartists&limit=1000&api_key=424df88f98fb9a993131121f6457c381&format=json`
    )
    .then(function (response) {
      let artists = response.data.artists.artist;
      // sorts the songs on the amount of listeners
      artists.sort((a, b) => {
        return b.listeners - a.listeners;
      });
      return cleanDataArray(artists.slice(0, 50), "world");
    })
    .catch(function (error) {
      console.error(error);
      return [];
    });
}
```

Het enige verschil bij de wereld is dat de wereld niet op volgorde staat. Wat ik daarom doe is alle nummers ophalen door het limit op 1000 te zetten. Dit zet ik dan in volgorde van hoeveelheid listeners met 
```
artists.sort((a, b) => {
        return b.listeners - a.listeners;
      });
```
Daarna return ik de top 50 door die eruit te slicen en op te schonen.