
# Backend Routes 

# HTML 
* GET / StaticPageController#root

# API EndPoints
## Users
* ```POST/api/users``` - Sign Up

## Authentication 
* ```POST/api/auth``` - Login
* ```DELETE/api/auth``` - Log Out

## Listing
* ```GET/api/listings``` - get all listings on place search
* ```GET/api/listings/:id``` - get details of specific listing

## Booking 
* ```GET/api/bookings/:userId``` - get all bookings of current user or listing 
* ```POST/api/bookings``` - create new booking for specific listings
* ```PATCH/api/bookings/:bookingId``` - Edit bookings Info
* ```DELETE/api/bookings/:bookingId``` - Delete all bookings
* ```DELETE/api/bookings/:id``` - delete specific bookings 

## Review 
* ```GET/api/reviews/:listingId``` - get all reviews for current listing
* ```POST/api/reviews``` - create new review for specific listings (listing id)
* ```PATCH/api/reviews/:reviewId``` - update review
* ```DELETE/api/reviews/:reviewId``` - delete specific reviews