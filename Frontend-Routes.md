# Frontend Routes

Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/products`
   * `ProductsIndex`
* `/products/new`
   * `ProductForm (New)`
* `/products/:productId`
   * `ProductShow`
* `/products/:productId/edit`
   * `ProductForm (Edit)`
* `/products/:productId/reviews/:id/edit`
   * `ReviewForm (Edit)`
* `/products/:productId/reviews`
   * `ReviewIndex`