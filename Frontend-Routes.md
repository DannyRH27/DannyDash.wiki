## Frontend Routes

### Components
Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * `SideBar`
    * `Main Component`
    * `CartSideBar`
    * `Footer`

### Frontend Routes
* `/`
  
  ### (No Address given)
  * `AddressEntryBar`
  * `LocalFavoritesIndex`
  * `FrontPage`

  ### (Address entered)

  * `CategoryIndexSlideBar`
  * `StoreIndex`
  * `CategoryIndex`

* `/stores-near-me`

  ### (No Address given)

  * `AddressEntryBar`
  * `StoreIndex`

  ### (Address entered)
  
  * `StoreIndex`

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/store/:storeId`
  * `StoreShow`
  * `MenuIndex`
    * `MenuNavBar`
    * `Menu`
      * `MenuItem`

* `/store/:storeId/reviews`
  * `ReviewIndex`
  
* `store/:storeId/review/new`
  * `ReviewForm`

* `store/:storeId/review/edit`
  * `ReviewForm`

* `/user/checkout/:cartId`
  * `CheckoutShow`
  * `Cart`
    * `CartItem`



  
  
 
  


