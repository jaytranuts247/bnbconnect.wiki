# Database Schema

## Users

| column name | data type | remarks |
| ----------- | --------- | ------- |
| id | ObjectId ||
| firstName | string ||
| lastName | string ||
| email | string | unique |
| password | string ||
| timestamps||

## Bookings 

| column name | data type | 
| ----------- | --------- | 
| id | ObjectId ||
| listing_id | string | 
| guest_id | string |
| checkIn | Date |
| checkOut | Date |
| createdAt | Date |
| updatedAt | Date |

## Listing

| column name | data type | 
| ----------- | --------- | 
| id | ObjectId |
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


## Reviews

| column name | data type | 
| ----------- | --------- | 
| id | ObjectId ||
|listing_id|String|
|  author_id|String|
|  author_name|String|
|  reviewContent|String|
|  accuracy|Number|
|  communication|Number|
|  cleanliness|Number|
|  location|Number|
|  checkin|Number|
|  value|Number|
|  createdAt|Date|
|  updatedAt| Date|

## Profile 

| column name | data type | 
| ----------- | --------- | 
| id | ObjectId ||
|user_id|String|
|intro|String|
|createdAt| Date|
|updatedAt| Date|
