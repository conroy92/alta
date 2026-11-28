# Alta Forecast

A one-page forecast for Alta, Utah ski days (Friday, Saturday and Sunday): temperature at 8am and noon, and new snow split into the night before, early morning, morning and afternoon.

Data comes live from the National Weather Service API (api.weather.gov) each time the page is opened. No sign-in or API key.

## Publishing changes

`index.html` has an `APP_VERSION` constant that must match `version.txt`. When you change the page, set both to the same new value (e.g. `date +%Y%m%d%H%M`). Phones that saved the page to their Home Screen compare the two on open and reload when `version.txt` is newer.
