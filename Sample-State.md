```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "firstuser@example.com"
      }, 
      2: {
        id: 2,
        email: "babyshark@ocean.com"
      }, 
      3: {
        id: 3,
        email: "fashionista4eva@email.com"
      }
    },
    profiles: {
      1: {
        id: 1,
        firstName: "demolition",
        lastName: "user",
        username: "DemoUser",
        about: "This is the demo user account!",
        pronouns: "they/them",
        website: "https://pinterest.com",
        avatar: "tinyurl.com/muwn9jcs",
        userId: 1
      }, 
      2: {
        id: 2,
        firstName: "Shan",
        lastName: "K",
        username: "shank35",
        about: "Super cool dude",
        pronouns: "he/him",
        website: null,
        avatar: null,
        userId: 2
      }, 
      3: {
        id: 3,
        firstName: null,
        lastName: null,
        username: null,
        about: null,
        pronouns: null,
        website: null,
        avatar: null,
        userId: 3
      }
    },
    pins: {
      1: {
        id: 1,
        title: "My First Pin!",
        description: "This is the first pin ever!",
        websiteUrl: "tinyurl.com/muwn9jcs",
        userId: 1
      },
      2: {
        id: 2,
        title: "Edgy fit",
        description: "Top: H&M, Pants: Uniqlo",
        websiteUrl: "tinyurl.com/muwn9jcs",
        userId: 1
      },
      3: {
        id: 3,
        title: "Shark outfit",
        description: "I got this from Etsy!",
        websiteUrl: "tinyurl.com/muwn9jcs",
        userId: 2
      }
    },
    boards: {
      1: {
        id: 1,
        name: "All Pins",
        userId: 1
      },
      2: {
        id: 2,
        name: "Cool Fits",
        userId: 1
      },
      3: {
        id: 3,
        name: "All Pins",
        userId: 2
      }
    }
  }
}
```