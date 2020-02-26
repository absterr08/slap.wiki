```javascript
{
  entities: {
    messages: {
      20: {
        id: 20,
        authorId: 11,
        channelId: 1,
        body: "whats up!",
      }
      21: {
        id: 21,
        authorId: 23,
        channelId: 1,
        body: "Hey everyone",
      }
      22: {
        id: 22,
        authorId: 25,
        channelId: 2,
        body: "Yeah",
      }
      23: {
        id: 22,
        authorId: 23,
        channelId: ,
        body: "sweet",
      }
    },
    channels: { //channels can be general/public or direct messages
      1: {
        id: 1,
        title: "General",
        userIds: [{all UserIds}]
      }
      2: {
        id: 2,
        title: "Random",
        userIds: [{all UserIds}]
      }
      3: {
        id: 1,
        title: "",
        userIds: [21, 22, 23]
      }
      4: {
        id: 1,
        title: "",
        userIds: [21, 22]
      }
    }

    users: {
      11: {
        id: 11,
        username: "a",
      }
      23: {
        id: 23,
        username: "b",
      },
      25: {
        id: 25,
        username: "c",
      }
    }
  },
  ui: {
    loading: true/false,
    errors: []
  },
  session: {
    id: 57,
    username: "a"
  }
}
```