The app components will have the following structure:

* Root
  * Browser Router
    * Provider
      * App
        * NavBar
        * Main
        * Footer    

The following will render in the App between NavBar and Footer:

* /
  * Homepage

* /login
  * SessionFormComponent

* /signup
  * SessionFormComponent

* /dashboard
  * DashboardComponent (Feed of all meetings & users in database, based on location)

* /profile/:id
  * ProfileComponent
    * AboutMeComponent
      * Sponsor/SponseeComponent
      * Interests/BioComponent
    * FollowersModalComponent
    * FollowingModalComponent
    * MeetingsModalAttended


* /meetings
  * MeetingsComponent
  * GoogleMapsComponent
* /meeting/:id
  * MeetingComponent
    * InfoComponent
    * HostComponent
  * MapApiComponent(shows meeting on a map)
 