<h2>Getting Started</h2>
This page will explain how to use this application. Will be updated toward the end of the project.


<h2>Examples</h2>
This section will provide examples. Will be updated toward the end of the project.


<h2>API References</h2>

Every Etsy API request begins with the base URL:
```https://openapi.etsy.com/v2/<path>?api_key=<my_api_key>```

### [Active Listings](https://www.etsy.com/developers/documentation/reference/listing)

| Name | Path | Description |
| --- | --- | --- |
| [Active](https://www.etsy.com/developers/documentation/reference/listing#method_findalllistingactive) | ```/listings/active``` | Finds all active Listings. |
| [Interesting](https://www.etsy.com/developers/documentation/reference/listing#method_getinterestinglistings) | ```/listings/interesting``` | Collects the list of interesting listings |
| [Trending](https://www.etsy.com/developers/documentation/reference/listing#method_gettrendinglistings) | ```/listings/trending``` | Collects the list of listings used to generate the trending listing page |
| [Shop Listings](https://www.etsy.com/developers/documentation/reference/listing#method_findallshoplistingsactive) | ```/shops/:shop_id/listings/active``` | Finds all active Listings associated with a Shop. |


### [Listing Image](https://www.etsy.com/developers/documentation/reference/listingimage)

| Name | Path | Description |
| --- | --- | --- |
| [All Images](https://www.etsy.com/developers/documentation/reference/listingimage#method_findalllistingimages) | ```/listings/:listing_id/images``` | Retrieves a set of ListingImage objects associated to a Listing. |
| [Image](https://www.etsy.com/developers/documentation/reference/listingimage#method_getimage_listing) | ```/listings/:listing_id/images/:listing_image_id``` | Retrieves a Image_Listing by id.|
| [Variation Image](https://www.etsy.com/developers/documentation/reference/listingvariationimage#method_getvariationimages) | ```/listings/:listing_id/variation-images``` | Gets all variation images on a listing |


### [Listing Product](https://www.etsy.com/developers/documentation/reference/listingproduct)

| Name | Path | Description |
| --- | --- | --- |
| [Product](https://www.etsy.com/developers/documentation/reference/listingproduct#method_getproduct) | ```/listings/:listing_id/products/:product_id``` | Get a specific offering for a listing |
| [Inventory](https://www.etsy.com/developers/documentation/reference/listinginventory#method_getinventory) | ```/listings/:listing_id/inventory``` | Get the inventory for a listing |
| [Offering](https://www.etsy.com/developers/documentation/reference/listingoffering#method_getoffering) | ```/listings/:listing_id/products/:product_id/offerings/:offering_id``` | Get a specific offering for a listing |



### [Shipping](https://www.etsy.com/developers/documentation/reference/shippinginfo#method_findalllistingshippingprofileentries)

| Name | Path | Description |
| --- | --- | --- |
| [Find Shipping](https://www.etsy.com/developers/documentation/reference/shippinginfo#method_findalllistingshippingprofileentries) | ```/listings/:listing_id/shipping/info``` | Retrieves a set of ShippingProfileEntries objects associated to a Listing. |
| [Get Shipping](https://www.etsy.com/developers/documentation/reference/shippinginfo#method_getshippinginfo) | ```/shipping/info/:shipping_info_id``` | Retrieves a ShippingInfo by id. |



### [Shops](https://www.etsy.com/developers/documentation/reference/shop)

| Name | Path | Description |
| --- | --- | --- |
| [Find Shop](https://www.etsy.com/developers/documentation/reference/shop#method_findallshops) | ```/shops``` | Finds all Shops. If there is a keywords parameter, finds shops with shop_name starting with keywords.|
| [Find Shop](https://www.etsy.com/developers/documentation/reference/shop#method_findallshops) | ```/shops?shop_name=<query>``` | Finds all Shops. If there is a keywords parameter, finds shops with shop_name starting with keywords.|
| [Get Shop](https://www.etsy.com/developers/documentation/reference/shop#method_getshop) | ```/shops/:shop_id``` | Retrieves a Shop by id. |
| [Listing Shop](https://www.etsy.com/developers/documentation/reference/shop#method_getlistingshop) | ```/shops/listing/:listing_id``` | Retrieves a shop by a listing id. |
| [Find User Shop](https://www.etsy.com/developers/documentation/reference/shop#method_findallusershops) | ```/users/:user_id/shops``` | Retrieves a set of Shop objects associated to a User. |
| [About](https://www.etsy.com/developers/documentation/reference/shopabout#method_getshopabout) | ```/shops/:shop_id/about``` | Retrieves a ShopAbout object associated to a Shop. |


### [Users](https://www.etsy.com/developers/documentation/reference/user)

| Name | Path | Description |
| --- | --- | --- |
| [Find Users](https://www.etsy.com/developers/documentation/reference/user#method_findallusers) | ```/users``` | Finds all Users whose name or username match the keywords parameter. |
| [Get User](https://www.etsy.com/developers/documentation/reference/user#method_getuser) | ```/users/:user_id``` | Retrieves a User by id. |
| [Profile](https://www.etsy.com/developers/documentation/reference/userprofile#method_finduserprofile) | ```/users/:user_id/profile``` | Returns the UserProfile object associated with a User. |
| [Find User Shop](https://www.etsy.com/developers/documentation/reference/shop#method_findallusershops) | ```/users/:user_id/shops``` | Retrieves a set of Shop objects associated to a User. |


### [Feedback](https://www.etsy.com/developers/documentation/reference/feedback)

| Name | Path | Description |
| --- | --- | --- |
| [Find Feedback](https://www.etsy.com/developers/documentation/reference/feedback#method_findalluserfeedbackasbuyer) | ```/users/:user_id/feedback/as-buyer``` | Retrieves a set of Feedback objects associated to a User.|
