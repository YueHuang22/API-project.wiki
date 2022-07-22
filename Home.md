### Database Schema:

![Screen Shot 2022-07-22 at 18 23 03](https://user-images.githubusercontent.com/93162290/180576185-3b1b0afb-6226-4b2f-921a-40688af548d9.png)

***

### Features List
* Groups
* Events

***

### Redux State Shape

    ```json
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
    ```