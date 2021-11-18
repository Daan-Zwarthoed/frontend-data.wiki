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

De api stuurt een hoop extra dingen mee zoals foto's van elke artiest of nummer wat ik niet nodig heb en wil hebben. Maar niet de positie van elk nummer of artiest in de ranglijst. Dus ik maak een nieuwe array aan met het land, positie en naam van het nummer of artiest.