```js
{
  entities: {
    workspaces:{
      25: {
        id: 25,
        name: "App Academy",
        ownerId: 13
      }
    },
    channels: {
      34: {
        id: 34,
        name: "April Cohort"       
      },
      49: {
        id: 49,
        name: "Golden Gate"
      }
    },
    directUser: {
        24: {
           id: 24, 
           userId: 2
        }
        36: {
          id: 36,
          userId: 49
        }
        89: {
          id: 89,
          userId: 90
        }
        190: {
          id: 190,
          userId: 100
        }
    }
    channelMessages: {
      46: {
        id: 46,
        channelId: 34,
        userId: 90,
        body: "this is a very cool chat room!"
      }
      90: {
        id: 90,
        channelId: 34, 
        userId: 190, 
        body: "I agree!"
      }
      100: {
        id: 100,
        channelId: 49,
        userId: 180,
        body: "first message!"
      }
    }
    userMessages: {
      60: {
        id: 60,
        userId: 80, 
        authorId: 90,
        userJoinId: 24, 
        body: "hello world"
      }
      190: {
        id: 190,
        userId: 90,
        authorId: 180,
        userJoinId: 24,
        body: "aoraorisent"
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```