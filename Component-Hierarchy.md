## Main Page
* Root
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
* State: entities

## Cheese List
* CheeseContainer
  * CheeseIndex
    * Component: CheeseIndexItem
* Route: /#/cheeseboard
* State: Cheeses, Reviews

## Cheese Show
* CheeseShowContainer
  * CheeseShow
   * CheeseReviewsIndex
* Route: /#/cheeses/:cheeseId 
* State: Cheeses, Reviews

## Add A Cheese
* CheeseFormContainer
  * CheeseForm
* Route: /#/cheeses/:cheeseId/new
* State: entities

## Profile
* UserShowContainer
  * Component: UserDetails
    * State: user[:id]
* Route: /#/user/:userId
* State: entities
