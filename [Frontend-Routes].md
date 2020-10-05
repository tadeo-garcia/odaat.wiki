# _HTML_
  * _GET /_
     * Renders home page
        * The home page includes a navigation bar with all features, as well as a footer with features


# _API Endpoints_

## users
  * _GET api/user/:id_
    * Returns a profile of a user based on a wildcard id.
  * _GET api/user/signup
    * sign-up for an account
  * _POST api/user/follow
    * Creates a relation between two users, where the current user id is given a follower_id, and the target user is the followed_id
  * _DELETE api/user/follow
    * Deletes a relation between two users, where the current user id is the follower_id, and the target user is the followed_id
  * _POST api/user/sponsor
    * Creates a relation between two users, where the current user id is given a sponsor_id, and the target user is the sponsee_id
  *_ POST api/user/sponsor
    * Deletes a relation between two users, where the current user id is given a sponsor_id, and the target user is the sponsee_id

## session
  * _POST api/session
    * Login to your account
  * _DELETE api/session
    * Logout of your account

## meetings
  * _GET api/meeting/:id/
    * Returns the meeting based on a wildcard id.
  * _POST api/meeting/new
    * Creates an instance of a meeting, where the host_id is based on the current user id of who is logged in
  * _DELETE api/meeting/cancel
    * Deletes an instance of a meeting, where the host_id is based on the current user id of who is logged in
  * _GET api/meeting/join 
    * Creates a relationship between current user and the selected meeting, representing user attending the meeting
  * _DELETE api/meeting/leave
    * Deletes a relationship between current user and the selected meeting, representing the user no longer attending the selected meeting
  
 

