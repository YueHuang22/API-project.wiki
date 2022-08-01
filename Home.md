
***

### Features List
* Groups
* Events

***

### Redux State Shape

    
    store = {
    session: {},
    events: {
        eventId: {
            eventData,
            groupId: "groupType string", //this is categoryId in the db schema image
            user: {user who is hosting event},
            venue: {
                venueData
            }
        optionalOrderedList: []
        },
    groups: {
        normalizedGroupData,
        users: {normalizedUserData},
        events: {normalizedEventData},
        optionalOrderedList: []
        }
    }
    