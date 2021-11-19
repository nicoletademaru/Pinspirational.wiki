[Back to Home page](https://github.com/nicoletademaru/Pinterest-FSP/wiki)

```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "johndoe1",
        email: "johnny123@gmail.com,
        followers: [2, 3],
        following: [3]
      },
      2: {
        id: 2,
        username: "maryberry1",
        email: "marydoe@yahoo.com,
        followers: [3],
        following: [1],
      },
      3: {
        id: 2,
        username: "hannahbananna",
        email: "hannahb@yahoo.com,
        followers: [1],
        following: [1, 2],
      }
    },
    pins: {
      1: {
        id: 1,
        title: "Top 5 fall boots",   
        media: "https://www.cuteshoes.com/photo/",
        category: "Fashion",
        description: "Find out what boot styles are in this fall and how to style them all.",
        authorId: 2,
      },
      2: {
        id: 2,
        title: "Easy Lasagna Recipe",   
        media: "https://www.yummyfoods.com/photo/",
        category: "Cooking",
        description: "Quick and easy lasagna that the whole family will love!",
        authorId: 1,
      }
    },
    pinboards: {
        1: {
           id: 1, 
           title: "Recipes",
           userId: 1
        },
        2: {
           id: 2, 
           title: "Outfit Ideas",
           userId: 2
        }
    },
    pinnings: {
        1: {
           id: 1, 
           pinId: 1,
           pinboardId: 2
        },
        2: {
           id: 1, 
           pinId: 2,
           pinboardId: 1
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
