## Frontend Routes

### Components
Our components are organized as follows:
* `Root`
  * `App`
    * `Modal`
    * `NavBar`
    * `SideBar`
    * `Main Component`
    * `CartSideBar`
    * `Footer`

### Frontend Routes
* `/`
  * `SearchBar`
  ### (No Address given)
  * `AddressEntryBar`
  * `LocalFavoritesIndex`
  * `FrontPage`

  ### (Address entered)

  * `StoreIndex`
  * `FilterIndex`
    * `FilterIndexItem`

  ### (Address entered)
  
  * `StoreIndex`
    * `StoreIndexItem`

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/home`
  * `StoreIndex`

* `/store/:storeId`
  * `StoreShow`
  * `MenuIndex`
    * `Menu`
      * `MenuItem`

* `/checkout`
  * `CheckoutIndex`
  * `CheckoutSideBar`

* `/orders`
  * `OrderIndex`

* `/orders/:orderId`
  * `OrderShow`

* `/users/:userId`
  * `UserShow`

* `/filters/:filter`
  * `StoreIndex`
    * `StoreIndexItem

* `/search/:fragment`
  * `StoreIndex`
    * `StoreIndexItem


  
  
 
  


