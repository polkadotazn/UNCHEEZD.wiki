## Main page
* App
  * NavBar
  * MainPage
  * Footer

## Session Form
* SessionFormContainer
  * SessionForm
* Routes: /#/login and /#/signup
* State: errors.login

## Global Feed
* ProfileIndexContainer 
  * CheeseReviewIndex
    * Component: CheeseReviewIndexItem
* Route: /#/home

## Cheese List
* CheeseContainer
  * CheeseIndex
    * Component: CheeseIndexItem
* Route: /#/cheeseboard

## Cheese Show
* CheeseShowContainer
  * CheeseShow
   * CheeseReviewsIndex
* Route: /#/cheeses/:cheeseId 

## Add A Cheese
* CheeseFormContainer
  * CheeseForm
* Route: /#/cheeses/:cheeseId/new

## Profile
* UserShowContainer
  * Component: UserDetails
    * State: user[:id]
* Route: /#/user/:userId

