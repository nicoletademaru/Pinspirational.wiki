```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "johndoe1",
        email: "johnny123@gmail.com,
      },
      2: {
        id: 2,
        username: "marieberry1",
        email: "mariedoe@yahoo.com,
      }
    },
    pins: {
      1: {
        id: 1,
        title: "This seasons fall boots",   
        media: "https://www.cuteshoes.com/photo/",
        category: "Fashion",
        description: "Find out what boot styles are in this fall and how to style them all.",
        author_id: 2,
      },
      2: {
        id: 2,
        title: "Easy Lasagna Recipe",   
        media: "https://www.yummyfoods.com/photo/",
        category: "Cooking",
        description: "Quick and easy lasagna that the whole family will love!",
        author_id: 1,
      }
    },
    pinboards: {
        1: {
           id: 1, 
           title: "Recipes",
           user_id: 1
        },
        2: {
           id: 2, 
           title: "Outfit Ideas",
           user_id: 2
        }
    },
    pinnings: {
        1: {
           id: 1, 
           pin_id: 1,
           pinboard_id: 2
        },
        2: {
           id: 1, 
           pin_id: 2,
           pinboard_id: 1
        }
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    pinForm: ["Please fill out all required fields"],
    pinboardForm: ["Title cannot be blank"]
  },
  session: { currentUserId: 25 }
}
```
