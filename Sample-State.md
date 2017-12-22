# Sample State

```
{
  entities: {
    events: {
      49: {
        id: 49,
        venue_id: 45,
        event_owner_id: 838,
        title: "Paradigms and Personae in the Medieval World: A Symposium in Honor of Elizabeth A. R. Brown",

        // note that these are formatted output from date:toLocaleString()
        // mvp events will all take place in new york city
        // all times served EST.

        event_category_ids: [15]
        event_start: ["03/16/2018, 08:00:00 PM"]
        event_end: ["03/16/2018, 10:00:00 PM"]
        description: "
Peggy Brown's distinguished scholarly career has been dedicated to combating inherited paradigms ("feudalism") and pursuing personae (Philippe le Bel). Join us in celebrating her scholarship at a one-day conference on March 16, 2018, at the Graduate Center. Additional information including complete program will be available soon.
We thank Steven Kruger and the Medieval Studies Certificate Program for their support, as well as the French and History Departments, and the Advanced Research Collaborative of the CUNY Graduate Center.",
        hero-image: "billets-paradigms-and-personae-363030519.png"
      }
    }
    users: {
      729: {
        id: 729,
        email: 'jessica.heyman@gmail.com',
        first_name: Jessica,
        last_name: Heyman,
        zip_code: 11011,
        emails_opt_in: true
        avatar_img: 'selfie_343dIANSSo.jpg',
        bookmarked_event_ids: [3,13,72,20],
        ticket_ids: [93948,94888,10933],
        owned_event_ids: [49, 848]
        // users can purchase tickets and make events in same account type
      },
      1044: {
        id: 1044,
        email: 'maxwell.scupham@gmail.com',
        first_name: Maxwell,
        last_name: Scupham,
        zip_code: 11385,
        emails_opt_in: true
        avatag_img: 'max_scupham_headshot_4932842rrr3.png'
        bookmarked_event_ids: [3,13,72,20],
        ticket_ids: [3998],
        owned_event_ids: []
      },
    },
    tickets: {
      // join table for users and events
      93948: {
        id: 93948,
        event_id: 49,
        ticket_holder_id: 72
        ticket_product_id: 92
      },
    },
    ticket_products: {

    // should this just be nested under events?
    // all ticket products belong to only one event.

      92: {
         id: 92,
         name: "Staff",
         price: 0
         max_available: nil
         // is there a better way to indicate no limit on this ticket type?
         sales_end: "04/11/2018, 10:00:00 PM"
         live: false
         // this is used to make tickets invisible.
         // event owners can manually assign these tickets to arbitrary emails in backend
      },
      93: {
         id: 93,
         name: "General Admission",
         price: 20
         max_available: 72,
         sales_end: "04/11/2018, 10:00:00 PM"
         promo_code: nil
         live: true
      },
      98: {
         id: 98,
         name: "VIP Admission",
         price: 25
         max_available: 147,
         sales_end: "04/11/2018, 10:00:00 PM"
         live: true
       }
    },
    venues: {
      45: {
        id: 45,
        name: 'The Keep',
        address: "205 Cypress Ave",
        city: Ridgewood,
        state: NY,
        zip: 11385,
        mapLink: https://www.google.com/maps/place/The+Keep/@40.7082781,-73.9196209,15z/
        event_ids: [49, 72],
        event_owner_ids: [729],
      }
    },
    categories: {
      id: 3,
      category_name: 'music',
      event_ids: [4,5,6,7,22,19,44]
    },
    bookmarks: {
      // join table between users and events
      727: {
        id: 727,
        event_id: 45,
        user_id: 493
      },
      729: {
        id: 729,
        event_id: 923,
        user_id: 493
      }
    }
  },
  ui: {
    loading: false,
    loginModal: false
  },
  errors: {
    login: ["Incorrect password"],
    NewEventForm: ["Event title cannot be blank"],
  },
  session: {
    id: 57,
    email: 'jessica.heyman@gmail.com',
  }
}
