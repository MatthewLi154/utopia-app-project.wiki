# FrontEnd Routes

Frontend will be organized like so: 
* `Root`
   * `Body`
      * `NavBar`
      * `Main Component`
      * `Footer` 

# Main Component Routes

## `/` (Not logged-in user)
* Landing/Splash Page

## `/home` (Logged-in User)
* Display all users

## `/login` 
* SessionFormModal

## `/signup`
* SessionForm

## `/profile/:profileId`
* Display Profile Information (including that of current user)
   * `/profile/:profileId/edit`
      * Edit your own user profile

## `/conversations`
* Display all conversations with Matched Users
   * `/conversations/:conversationId/`
      * Display specific conversation with a Matched User

## `/matches`
* Display all Matched Users

