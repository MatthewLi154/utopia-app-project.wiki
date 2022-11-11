# Backend Routes

## Users
* `GET /api/users` - Displays current user information, matched users
* `POST /api/users` - Create New User
* `GET /api/users/:userId` Returns specific user's info

## Session
* `POST /api/session` - login user
* `DELETE /api/session` - logout user

## Profiles
*  `GET /api/profiles` - Returns all users' profile
*  `GET /api/profiles/:id` - Returns specific user profile
* `POST /api/profiles` - Create a User profile(along with questionairre)
* `PUT /api/profiles/:user_id` - Edit User Profile
* `DELETE /api/profiles/:user_id` - Delete User Profile

## Matches
* `GET /api/matches` 