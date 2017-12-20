```
{
  entities: {
    projects: {
      3: {
        id: 3,
        title: "magnetic bottle opener",
        body: "how to create a bottle opener that is magnetic, with pictures",
        pictures: [step1.img_url, step2.img_url, step3.img_url],
        author_id: 4,
        favorites/ follows: 1490,
        comment_ids: [1, 2, 9],
        // current_user_followed allows us to know whether to delete a favorite for a project
        current_user_favorited: false
      },
     6: {
        id: 6,
        title: "coffee mixer",
        body: making a small but powerful coffee mixer",
        pictures: [step1.img_url, step2.img_url, step3.img_url, step4.img_url],
        author_id: 7,
        favorites/ follows: 14,
        comment_ids: [13, 18, 29],
        // current_user_followed allows us to know whether to delete a favorite for a project
        current_user_favorited: true
      },
      8: {
        id: 8,
        title: "laptop halogram",
        body: "making a hologram for medium sized screens, laptops and small desktop screens",
        pictures: [step1.img_url, step2.img_url, step3.img_url, step4.img_url, step5.img_url, step6.img_url],
        author_id: 6,
        favorites/ follows: 643,
        comment_ids: [22, 31, 32],
        // current_user_followed allows us to know whether to delete a favorite for a project
        current_user_favorited: false
      },
    },
    users: {
      4: {
        id: ,
        username: "3Dnicholas",
        email: 3Dnicholas@example.com
      }
      8: {
        id: 8,
        username: "woodskillz",
        email: woodskillz@example.com
      }
    }
  },
  ui: {
    loading: true/false,
    //which picture is viewed on this current show page:
    picture_url: step1.img_url
  },
  errors: {
    show: ["already following this project"],
  },
  session: {
    id: 7,
    username: "mberman",
    email: "mberman@example.com",
  }
}
```