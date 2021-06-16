# Database Schema

* Users

| column name | data type | 
| ----------- | --------- | 
| id | integer | 
| firstName | string | 
| lastName | string | 
| email | string | 
| password | string | 
| timestamps||


* Bookings 

| column name | data type | 
| ----------- | --------- | 
| listing_id | string | 
| guest_id | string |
| checkIn | Date |
| checkOut | Date |
| createdAt | Date |
| updatedAt | Date |

* Listing

| column name | data type | 
| ----------- | --------- | 
|title|string|
|type|string|
|location|string|
|pricePerNight| string|
|ratings|string |
|reviewNumber| string|
|coords|Object|
|locationInfo| Object|
|city|string|
|avgRating|Number |
|kickerContent|string|
|previewAmenityNames| [string]|
|roomAndPropertyType|string|
|publicAddress|string|
|user|Object|
|images|[{ id: String, picture: String }]|
|serviceFee|Object|
|cleaningFee|Object|
|previewInfo|[string]|
|amenities|[string]|
|listingLink|string|


* Reviews