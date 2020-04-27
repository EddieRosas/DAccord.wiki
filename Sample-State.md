```javascript 
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Sleeper26",
        server_memberships: [1, 3],
        owned_servers: [3],
      },
      2: {
        id: 2,
        username: "CaptainCrunch123",
        server_memberships: [2],
        owned_servers: [2],
      },
      3: {
        id: 3,
        username: "BoJangles1337",
        server_memberships: [1, 2, 3],
        owned_servers: [],
      }
    },
    servers: {
      1: {
        id: 1,
        name: "TheFridge",
        owner_id: 1,
        channel_ids: [1, 2],
        members: [1, 3]
      },
      2: {
        id: 1,
        name: "notAsCoolServer",
        owner_id: 2,
        channel_ids: [3, 4],
        members: [2]
      }
    },
    channels: {
      1: {
        id: 1,
        name: "general",
        server_id: 1,
        message_ids: [1, 2]
      },
      2: {
        id: 2,
        name: "ragequit",
        server_id: 1,
        message_ids: [3]
      },
      3: {
        id: 3,
        name: "general",
        server_id: 2,
        message_ids: []
      }
    },
    messages: {
      1: {
          id: 1,
          body: "this game is rigged",
          author_id: 3,
          channel_id: 1
      },
      2: {
          id: 2,
          body: "you're just bad",
          author_id: 1,
          channel_id: 1
      }
      3: {
          id: 3,
          body: "sleeper26 is a scrub!",
          author_id: 3,
          channel_id: 2
      }
    },
    directMessages: {
      1: {
          id: 1, 
          body: "hello, friend",
          author_id: 1,
          recipient_id: 3
      },
      2: {
          id: 2,
          body: "i'm not your friend, friend",
          author_id: 3,
          recipient_id: 1
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    session: ["Incorrect username/password combination"],
    messages: ["Message cannot be blank"],
    servers: ["Only admins have the power to do this!"]
  },
  session: { currentUserId: 1 }
}
```