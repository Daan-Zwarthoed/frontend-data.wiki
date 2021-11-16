```
function cleanDataArray(array, countryOrWorld) {
  const newArray = [];
  for (let i = 0; i < array.length; i++) {
    newArray[i] = {};
    newArray[i].country = countryOrWorld;
    newArray[i].position = i + 1;
    newArray[i].name = array[i].name;
  }
  return newArray;
}
```

De api stuurt een hoop extra dingen mee zoals foto's van elke artiest of nummer wat ik niet nodig heb en wil hebben. Dus ik haal snel alle data door deze functie om te zorgen dat ik alleen maar het land, de positie en naam heb.