```js
{
  entities: {
    users: {
      demo: {
        id: 1,
        email: "firstuser@example.com",
        firstName: "demolition",
        lastName: "user",
        username: "demo",
        about: "This is the demo user account!",
        pronouns: "they/them",
        website: "https://pinterest.com",
        gender: "capybara",
        country: "Antarctica"
      }, 
      shank35: {
        id: 2,
        email: "babyshark@ocean.com",
        firstName: "Shan",
        lastName: "K",
        username: "shank35",
        about: "Super cool dude",
        pronouns: "he/him",
        website: null,
        gender: "Male",
        country: "Belgium"
      }, 
      fashionista4eva: {
        id: 3,
        email: "fashionista4eva@email.com",
        firstName: "fashionista4eva",
        lastName: null,
        username: "fashionista4eva",
        about: null,
        pronouns: null,
        website: null,
        gender: "Female",
        country: null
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
    },
    follows: {
      1: {
        id: 1,
        followerId: 1,
        followingId: 2
      }, 
      2: {
        id: 2,
        followerId: 2,
        followingId: 1
      }, 
      3: {
        id: 3,
        followerId: 3,
        followingId: 1
      },
      4: {
        id: 4,
        followerId: 3,
        followingId: 2
      }
    },
    boardPins: {
      1: {
        id: 1,
        boardId: 1,
        pinId: 1
      }, 
      2: {
        id: 2,
        boardId: 1,
        pinId: 2
      },
      3: {
        id: 3,
        boardId: 2,
        pinId: 2
      },
      4: {
        id: 4,
        boardId: 3,
        pinId: 3
      }
    },
    errors: {
      emailErrors: [
        "Deja vu! That email's taken.",
        "Hmm... That doesn't look like an email address."
      ],
      passwordErrors: [
        "The password you entered is incorrect. Try again or reset your password.", 
        "Please make a stronger password.",
        "Your password is too short! You need 6+ characters."
      ],
      usernameErrors: [
        "That username is already taken.",
        "A username must contain only numbers and letters."
      ]
    },
    modal: {
      modalState: [true, false]
    }
  }
}
```