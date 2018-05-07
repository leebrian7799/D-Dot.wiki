
{

  entities: {

    photos: {

      1: {

        id: 1,

        title: 'picture1',

        description: 'picture 1 description',

        image: image_url,

        author_id: 8,

      },

      2: {

        id: 2,

        title: 'picture2'

        description: 'picture 2 description',

        image: image_url,

        author_id: 9,

      }

    },

    comments: {

      1: {

        id: 1,

        author_id: 6

        photo_id: 2,

        body: "comment body 1"

      }

      2: {

        id: 2,

        author_id: 6,

        photo_id: 1,

        body: "comment body 2"

      }

    },

    users: {

      8: {

        id: 8,

        username: 'Brian',

        description: "Brian L",

        about: "Brian L is tired like really tired."

        profile_picture: 'image_url',

        profile_url: 'www.heroku.com/brian',

        photos: [1, 2],

      },

    },

  session: {

    id: 121,

    username: "Brian",

  },

  ui: {

    loading: true/false

  },

  errors: {

    sign_up: ["Does not meet requirement"],

    log_in: ["Invalid Username or Password."]

  }

}