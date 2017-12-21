```
javascript
{
  entities: {
    messages: {
      20: {
        id: 20,
        authorId: 11,
        channelId: 1,
        body: "whats up!",
        reactionIds: [1, 2]
      }
      21: {
        id: 21,
        authorId: 23,
        channelId: 1,
        body: "Hey guys",
        reactionIds: [3]
      }
      22: {
        id: 22,
        authorId: 25,
        channelId: 2,
        body: "Yeah",
        reactionIds: []
      }
      23: {
        id: 22,
        authorId: 23,
        channelId: ,
        body: "Yeah",
        reactionIds: []
      }
    },

    messageReactions: {
      1: {
        img_url: "thumbs_up",
        messageId: "20",
        userId: "23"
      }
      2: {
        img_url: "heart",
        messageId: "20",
        userId: "25"
      }
      3: {
        img_url: "laughing face",
        messageId: "21",
        userId: "23"
      }
    }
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
        username: "blue_macaw",
        channelIds: [1, 2, 3],
        reactedMessageIds: []
      }
      23: {
        id: 23,
        username: "blue_parakeet",
        channelIds: [1, 2],
        reactedMessageIds: [20, 21]
      },
      25: {
        id: 25,
        username: "blue_toucan",
        channelIds: [1, 2, 3, 4],
        reactedMessageIds: [20]
      }
    }
  },
  ui: {
    loading: true/false
  },
  session: {
    id: 57,
    username: "blue_hawk",
    img_url: ""
  }
}
```