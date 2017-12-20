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
        comment_ids: [13, 18, 29],
        // current_user_followed allows us to know whether to delete a favorite for a project
        current_user_favorited: false
      },
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg"
      }
      23: {
        id: 23,
        username: "blue_parakeet",
        img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg"
      },
      25: {
        id: 25,
        username: "blue_toucan",
        img_url: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: {
    id: 7,
    username: "mberman",
    email: "mberman@example.com",
  }
}