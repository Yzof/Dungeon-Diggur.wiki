```js
{
  entities: {
    galleries: {
      1: {
        id: 1,
        user_id: 5,
        images: {
          1: {
            id: 1,
            gallery_id: 1,
            user_id: 5,
            image_url: "/app/assets/images/kobold.png"
          },
          4: {
            id: 4,
            gallery_id: 1,
            user_id: 5,
            image_url: "/app/assets/images/orc.png"
          },
          13: {
            id: 13,
            gallery_id: 1,
            user_id: 5,
            image_url: "/app/assets/images/orc_captain.png"
          }
        },
        // Tags have id's
        tags: [2, 6, 15],
        upvotes: 212,
        downvotes: 59,
        hasBeenVoted: true,
        created_at: 16567846321,
        updated_at: 16567846321
      }
      2: {
        id: 2,
        user_id: 3,
        images: {
          2: {
            id: 2,
            gallery_id: 2,
            user_id: 3,
            image_url: "/app/assets/images/floor_1_entrance.png"
          },
          3: {
            id: 3,
            gallery_id: 2,
            user_id: 3,
            image_url: "/app/assets/images/floor_1_main.png"
          },
          10: {
            id: 10,
            gallery_id: 2,
            user_id: 3,
            image_url: "/app/assets/images/floor_2.png"
          }
        },
        // Tags have id's
        tags: [14],
        upvotes: 20,
        downvotes: 34,
        has_been_voted: false,
        created_at: 1656783518,
        updated_at: 1656783518
      }
    },
    users: {
      3: {
        id: 3,
        username: "DungeonMaster"
      },
      5: {
        id: 5,
        username: "PlayerHater"
      }
    },
    comments: {
      1: {
        id: 1,
        body: "Your orc needs a bigger nose",
        parent_id: null,
        gallery_id: 1,
        user_id: 3,
        upvotes: 5,
        downvotes: 0,
        has_been_voted: false
      }
    }
  },
  ui:{
    loading: true/false,
  },
  errors:{
    login: ['Incorrect username/password combination'],
    galleryForm: ["Invalid Gallery"]
  }
}
```