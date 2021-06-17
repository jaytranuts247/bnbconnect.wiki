# Frontend Routes

BnbConnect is a single page application organized as:

* ```Root```
  * ```App```
    * ```Header```
    * ```Main```
    * ```Footer```

Ther following routes, defined in App, will render components between Header and Footer.

* ```/``` or ```/home```
  * ```Home```
* ```/search```
  * ```SearchPage.component```
    * ```SearchListing.component```
      * ```StayItem.component```
    * ```MapSearch.component```
      * ```GoogleMapReact```
* ```/listings/:listing_id```
  * ```DateRange```
  * ```MapListing.component```
* ```/bookings```
  * ```Booking.component```
* ```/Profile```
  * ```Profile.component```