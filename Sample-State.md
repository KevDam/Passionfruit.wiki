# Sample State

```js
{
  entities: {
    users: {
      36: {
        id: 36,
        display_name: "Kayla Hoopla",
        age: 22,
        location: "85719",
        gender: "F",
        img_url: "url"
      }
      422: {
        id: 36,
        display_name: "Brooke Stanley",
        age: 23,
        location: "85308",
        gender: "F",
        img_url: "url"
      }
    },

    conversations: {
      683: {
        id: 683,
        lastMessage: "Hey!",
        initiatorId: "422"
        receiverId: "6901"
      }
    },
    messages: {
       id: 5891,
       senderId: 1,
       recipientId: 36,
       conversationId: 683,
       body: "Hey!"
    }
  },
  errors: {
    login: ["Could not find a user with that username/password"],
    signup: ["Invalid signup information"]
  },
  ui: {
    loading: false
  },
  session: {
    currentUserId: 1658
  }
}
```