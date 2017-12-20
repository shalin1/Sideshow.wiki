## General
<<<<<<< HEAD
    App
      NavBar
      MainPage (all other components rendered here)
      Footer

## Home / Event Index
    SearchFormContainer
        SearchForm
    EventIndexContainer
        EventIndex
            EventIndexItem
                EventBookmarkButton
    CategoriesIndexContainer
        CategoriesIndex
            CategoriesIndexItem

=======
* App
*   NavBar
*   MainPage (all other components rendered here)
*   Footer

## Home / Event Index
   *  SearchFormContainer
*         SearchForm
*     EventIndexContainer
*         EventIndex
*             EventIndexItem
*                 EventBookmarkButton
*     CategoriesIndexContainer
*         CategoriesIndex
*             CategoriesIndexItem
>>>>>>> 8941600c672fe4dd1ec27d5efa0c470682212002
[[/images/home_event_index.png]]

## Event Show Page
    EventShowContainer
        EventShow
            (via register button...)
            EventRegistrationModalFormContainer
                EventRegistrationModalForm

[[/images/event_show.png]]

## New Event Page
    NewEventFormContainer
        NewEventForm

## Edit Event Page
    PatchEventFormContainer
        PatchEventForm

[[/images/event_create.png]]

## Auth
    (takes place in modal)
        EmailFormContainer
            EmailForm
            (if new user)
                NewUserFormContainer
                  NewUserForm
            (if returning user)
                NewSessionFormContainer
                  NewSessionForm

[[/images/session_model_entry.png]]
[[/images/sign_in.png]]
[[/images/sign_up.png]]

## Categories Index
    CategoriesIndexContainer
      CategoriesIndex
        CategoriesIndexItem

[[/images/categories_index.png]]

## Category Show
    CategoryShowContainer
      CategoryShow
        CategoryShowItem
        
[[/images/categories_show.png]]

## Saved Event Page
    SavedEventsContainer
      SavedEvents
        SavedEvent

## Your Events Page
    YourEventsContainer
      YourEvents
        YourEvent

[[/images/saved_events.png]]
