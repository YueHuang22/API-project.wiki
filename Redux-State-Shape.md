### Redux State Shape

    
    store = {
    session: {
        firstName,
        lastName,
        email,
        password
    },
    groups: {
        normalizedGroupData,
        users: {normalizedUserData},
        events: {normalizedEventData},
        }
    },
    events: {
        eventId: {
            eventData,
            groupId,
            user: {user who is hosting event},
            venue: {
                venueData
            }
        },
    
    