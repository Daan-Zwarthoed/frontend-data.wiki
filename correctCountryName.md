```
function correctCountryName(country) {
  switch (country) {
    case "United States of America":
      return "United States";
    case "Russia":
      return "Russian Federation";
    case "Syria":
      return "Syrian Arab Republic";
    case "Libya":
      return "Libyan Arab Jamahiriya";
    case "W. Sahara":
      return "Western Sahara";
    case "Eq. Guinea":
      return "Equatorial Guinea";
    case "Tanzania":
      return "Tanzania, United Republic of";
    case "Central African Rep.":
      return "Central African Republic";
    case "Czechia":
      return "Czech Republic";
    case "Bosnia and Herz.":
      return "Bosnia and Herzegovina";
    case "Dominican Rep.":
      return "Dominican Republic";
    case "Somaliland":
      return "Somalia";
    case "Vietnam":
      return "Viet Nam";
    case "Laos":
      return "Lao People's Democratic Republic";
    case "South Korea":
      return "Korea, Republic of";
    default:
      return country;
  }
  // Cant find the right name for Kosovo, North Korea, Dem. Rep. Congo and Iran
}
```
Sommige landen hebben vanuit de json file die ik inlaad een andere naam dan de naam die de last.fm api nodig heeft. Wat ik hier dus doe is dat ik de naam verander van de naam die uit de json file komt naar de naam die de api nodig heeft. Voor Kosovo, Noord korea, congo en Iran heb ik geen geaccepteerde keys kunnen vinden.