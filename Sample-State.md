## Sample Slice of State

```{
  entities: {
    users: {
      1: {
        id: 1,
        username: “",
        email: “”,
        channels: [1,3,5],
      },
      2: {
        id: 2,
        username: “",
        email: “”,
        channels: [2,4,6],
      }
    },
    channels: {
      11: {
        id: 11,
        name: "",
        description: “”,
	admin_id: 1,
        is_dm: true,
        is_private: false  
      },
      12: {
        id: 12,
        name: "",
        description: “”,
	admin_id: 1,
        is_dm: false,
        is_private: true       
      }
    },
    messages: {
      11: {
        id: 11,
        user_id: 2,
        parent_id: ,
        channel_id: 11,
	body: “”   
      },
      14: {
        id: 14,
        user_id: 1,
        parent_id: ,
        channel_id: 12,
	body: “”   
      }
    },
    memberships: {
      13: {
        id: 13,
        user_id: 2,
        channel_id: 4,   
       },
      14: {
        id: 14,
        user_id: 1,
        channel_id: 3,  
      },
	}
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    messageForm: ["Message body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```