<table>
  <thead>
    <tr>
      <th><b>API</b></th>
      <th><b>Description</b></th>
      <th><b>Request Body</b></th>
      <th><b>Response Body</b></th>
    </tr>
  </thead>
  <tr>
    <td colspan="4"><b>Notes</b></td>
  </tr>
  <tr>
    <td>POST /api/scotches/notes/{scotchId}</td>
    <td>Adds a new note to the specified scotch</td>
    <td>Note</td>
    <td>Scotch</td>
  </tr>
  <tr>
    <td>PUT /api/scotches/notes/{scotchId}</td>
    <td>Updates a note for the specified scotch</td>
    <td>Note</td>
    <td>Scotch</td>
  </tr>
  <tr>
    <td>DELETE /api/scotches/notes/{scotchId}</td>
    <td>Removes a note from the specified scotch</td>
    <td>Note</td>
    <td>Scotch</td>
  </tr>
  <tr>
    <td colspan="4"><b>Prices</b></td>
  </tr>
  <tr>
    <td>POST /api/scotches/prices/:scotchId</td>
    <td>Add a price point to the specified scotch</td>
    <td>Price</td>
    <td>Scotch</td>
  </tr>
</table>

PUT /api/scotches/prices/:scotchId
Updates the price point on a specified scotch
Price
Scotch
DELETE /api/scotches/prices/:scotchId
Removes a price point from the specified scotch
Price
Scotch
GET /api/prices 
Returns a list of all price points for all scotches (price list)
None
Array of Prices
Regions
GET /api/regions
Returns a list of regions (lookup table
None
Array of Regions
POST /api/regions
Adds a new region
Region
Region
GET /api/regions/:regionId
Retrieves a specified region
None
Region
PUT /api/regions/:regionId
Updates the specified region
Region
Region
DELETE /api/regions/:regionId
Removes the specified region
Region
Region
Scotches
GET /api/scotches
Retrieves list of all scotches
None
Array of Scotches
POST /api/scotches
Creates a new scotch entry
Scotch
Scotch
GET /api/scotches/:scotchId
Retrieves specified scotch
None
Scotch
PUT /api/scotches/:scotchId
Updates the specified scotch
Scotch
Scotch
DELETE /api/scotches/:scotchId
Removes the specified scotch
Scotch
Scotch
Styles
GET /api/styles
Retrieves list of all styles (lookup table)
None
Array of Styles
POST /api/styles
Creates a new style entry
Style
Style
GET /api/styles/:styleId
Retrieves the specified style
None
Style
PUT /api/styles/:styleId
Updates the specified style
Style
Style
DELETE /api/styles/:styleId
Removes the specified style
Style
Style
Tastings
POST /api/scotches/tastings/:scotchId
Add a new tasting note to the specified scotch
Tasting Note
Scotch
PUT /api/scotches/tastings/:scotchId
Updates a tasting note on the specified scotch
Tasting Note
Scotch
DELETE /api/scotches/tastings/:scotchId
Removes a tasting note from the specified scotch
Tasting Note
Scotch
GET /api/tastings
Returns a list of all tasting notes for all scotches
None
Array of Tastings
Users
POST /api/auth/signup
Creates a new user record
User
User
POST /api/auth/signin
Authenticates the logging in user
User
User
POST /api/auth/signout
Logs the current user out
None
None
Wishlists
GET /api/wishlists
Retrieves a list of all wish lists
None
Array of Wishlists
POST /api/wishlists
Creates a new wish list record
Wishlist
Wishlist
GET /api/wishlists/:wishlistId
Retrieves the specified wish list
None
Wishlist
PUT /api/wishlists/:wishlistId
Updates the specified wish list
Wishlist
Wishlist
DELETE /api/wishlists/:wishlistId
Removes the specified wish list
Wishlist
Wishlist
POST /api/scotches/wishlists/:scotchId'
Adds an existing wish list to the specified scotch
Wishlist
Scotch
DELETE /api/scotches/wishlists/:scotchId'
Removes a wish list from the specified scotch
Wishlist
Scotch
GET /api/wishlists/byName/:wishListName
Retrieves the specified wishlist using it’s name as the identifier instead of it’s ID
None
Wishlist
