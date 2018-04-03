```js
{
  entities: {
    galleries: {
      1: {
        id: 1,
        user_id: 5,
        // Tags have id's
        tags: [2, 6],
        created_at: 16567846321,
        updated_at: 16567846321
      }
      2: {
        id: 2,
        user_id: 3,
        // Tags have id's
        tags: [14],
        created_at: 1656783518,
        updated_at: 1656783518
      }
    },
    images: {
      1: {
        id: 1,
        gallery_id: 1,
        image_url: "/app/assets/images/kobold.png"
      },
      2: {
        id: 2,
        gallery_id: 2,
        image_url: "/app/assets/images/floor_1_entrance.png"
      },
      3: {
        id: 3,
        gallery_id: 2,
        image_url: "/app/assets/images/floor_1_main.png"
      },
      4: {
        id: 4,
        gallery_id: 1,
        image_url: "/app/assets/images/orc.png"
      },
      10: {
        id: 10,
        gallery_id: 2,
        image_url: "/app/assets/images/floor_2.png"
      },
      13: {
        id: 13,
        gallery_id: 1,
        image_url: "/app/assets/images/orc_captain.png"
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
        user_id: 3
      },
    tags: {
      2: {
        id: 2,
        name: "dungeon",
        gallery_id: 1
      },
      6: {
        id: 6,
        name: "high-level",
        gallery_id: 1
      },
      14: {
        id: 14,
        name: "work in progress"
        gallery_id: 2
      }
    }
    }
    votes: {
      1: {
        id: 1,
        targetable_type: "gallery",
        targetable_id: 1,
        current_user_vote: null,
        upvotes: 234,
        downvotes: 62
      },
      2: {
        id: 2,
        targetable_type: "comment",
        targetable_id: 1,
        current_user_vote: "up",
        upvotes: 12,
        downvotes: 35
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