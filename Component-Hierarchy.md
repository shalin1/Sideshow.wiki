## General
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

## Event Show Page
    EventShowContainer
        EventShow
            EventRegistrationModalFormContainer
                EventRegistrationModalForm


## Event Registration Modal
    EventRegistrationContainer
        EventRegistrationForm


## New Event Page
    NewEventFormContainer
        NewEventForm

## Edit Event Page
    PatchEventFormContainer
        PatchEventForm

## Auth
    (takes place in fullscreen modal -- see eventbrite site for functionality, it's nice)
        EmailFormContainer
            EmailForm
                (if new user)
                NewUserFormContainer
                  NewUserForm
                (if returning user)
                NewSessionFormContainer
                  NewSessionForm

## Categories Index
    CategoriesIndexContainer
      CategoriesIndex
        CategoriesIndexItem

## Category Show
    CategoryShowContainer
      CategoryShow
        CategoryShowItem


## User Show
    SavedEventsContainer
      SavedEvents
        SavedEvent
    YourTicketsContainer
      YourTicketsIndex
        YourTicket
    YourEventsContainer
      YourEventsIndex
        YourEvent
