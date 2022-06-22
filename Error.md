code uitleggen en process

```js
adressButton.addEventListener('click', async () => {
  if (zipCode.value && houseNumber.value) {
    zipCode.value.toUpperCase();
    fetch(
      `https://api.myptv.com/geocoding/v1/locations/by-text?searchText=${zipCode.value}%20${houseNumber.value}&countryFilter=NL`,
      {
        method: 'GET',
        headers: { apiKey: API_KEY },
      }
    )
      .then((response) => response.json())
      .then((apiData) => {
        const data = apiData.locations;
        if (data[0].locationType === 'POSTAL_CODE') {
          errorMessage.textContent = 'Adress is onjuist';
        }
        if (data[0].locationType === 'EXACT_ADDRESS') {
          city.textContent = data[0].address.city;
          street.textContent = data[0].address.street;
          zipCodeText.textContent = data[0].address.postalCode;
          province.textContent = data[0].address.state;

          cityInput.value = data[0].address.city;
          streetInput.value = data[0].address.street;
          zipCodeTextInput.value = data[0].address.postalCode;
          provinceInput.value = data[0].address.state;
          latInput.value = data[0].referencePosition.latitude;
          lngInput.value = data[0].referencePosition.longitude;
        }
      })
      .catch((error) => {
        throw error;
      });
  }
});
```