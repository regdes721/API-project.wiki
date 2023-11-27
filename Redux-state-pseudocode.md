state = {
  events: {
    allEvents: {
      [eventId]: {
        Group: {
          city: string,
          id: number,
          name: string,
          state: string
        },
        Venue: {
          city: string,
          id: number,
          state: string
        },
        description: string,
        endDate: string,
        groupId: number,
        id: number,
        name: string,
        numAttending: number,
        previewImage: string,
        startDate: string,
        type: string,
        venueId: number
      }
    },
    singleEvent: {
      [eventId]: {
        EventImages: [
          [index]: {
            id: number,
            preview: boolean,
            url: string
          }
        ], 
        Group: {
          city: string,
          id: number,
          isPrivate: boolean,
          name: string,
          state: string
        },
        Venue: {
          address: string,
          city: string,
          id: number,
          lat: float,
          lng: float,
          state: string
        },
        capacity: number,
        description: string,
        endDate: string,
        groupId: number,
        id: number,
        name: string,
        numAttending: number,
        price: float,
        startDate: string,
        type: string,
        venueId: number
      }
    }
  },
  groups: {
    allGroups: {
      [groupId]: {
        about: string,
        city: string,
        createdAt: string,
        id: number,
        isPrivate: boolean,
        name: string,
        numMembers: number,
        organizerId: number,
        previewImage: string,
        state: string,
        type: string,
        updatedAt: string
      }
    }, 
    singleGroup: {
      [groupId]: {
        GroupImages: [
          [index]: {
            id: number,
            preview: boolean,
            url: string
          }
        ],
        Organizer: {
          firstName: string,
          id: number,
          lastName: string
        },
        Venues: [
          [index]: {
            address: string,
            city: string,
            id: number,
            lat: float,
            lng: float,
            state: string
          }
        ],
        about: string,
        city: string,
        createdAt: string,
        id: number,
        isPrivate: boolean,
        name: string,
        numMembers: number,
        organizerId: number,
        state: string,
        type: string,
        updatedAt: string
      }
    }
  },
  session: {
    user: {
      email: string,
      firstName: string,
      id: number,
      lastName: string,
      username: string
    }
  }
}