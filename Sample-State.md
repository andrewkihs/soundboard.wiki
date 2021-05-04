```js
{
  entities: {
    users: {
      1: {
        id: 1, // example of logged in user, private information and info shown in bio are displayed
        username: "aphextwin1",
        email: "RichardDJames@gmail.com",
        displayName: "Aphex Twin",
        age: 49,
        gender: "Male",
        bio: "British composer going by the name of Aphex Twin..",
        city: "Cornwall",
        country: "England",
        firstName: "Richard",
        lastName: "James",
        avatarImg: "windowlicker.png",
        headerImg: "printworks_2003.jpg",
      },
      2: {
        id: 2, // Logged in user will generally only see these attributes of other users when scrolling
        displayName: "Sophie",
        avatarImg: "pc_music.jpg",
      },
      3: {
        id: 3,
        username: "disco_stu_official",
        displayName: "DJ Stu",
        avatarImg: "simpsons_cast.jpg",
      },
      songs: {
        4: {
          id: 4,
          title: "Windowlicker",
          authorId: 1,
          description: "Reupload of one of my most popular songs",
          likes: 2,
          tags: ["IDM", "Experimental", "Electronic"],
        },
        12: {
          id: 12,
          title: "Disco Mix 1970",
          description: "I was the disco guy in the Simpsons",
          tags: ["Disco", "80s", "Soul-Train"],
        },
        13: {
          id: 13,
          title: "Avril 14th",
          description: "I was the disco guy in the Simpsons",
          tags: ["IDM", "Ambient", "Experimental"],
        },
      },
      playlists: {
        3: {
          id: 3,
          title: "Aphex Twin songs",
          authorID: 2,
        },
        4: {
          id: 4,
          title: "Hyperpop",
          authorID: 2,
        },
      },
      likes: {
        // combination of liker/songID is unique
        1: {
          id: 1,
          likerID: 1,
          songID: 4,
        },
        4: {
          id: 4,
          likerID: 2,
          songID: 3,
        },
      },
      comments: {
        1: {
          id: 1,
          userId: 2,
          songId: 13,
          body: "This is a beautiful song. Thanks for posting",
        },
        2: {
          id: 2,
          userId: 2,
          songId: 13,
          body: "Where is the disco groove??",
        },
      },
      follows: {
        1: {
          id: 1,
          followerID: 2,
          followeeID: 1,
        },
        3: {
          id: 3,
          followerID: 3,
          followeeID: 1,
        },
      },
      tags: {
        // name of tag and how ID to be used as reference
        1: {
          id: 1,
          tagName: "IDM",
        },
        2: {
          id: 2,
          tagName: "Experimental",
        },
      },
      playlistJoins: {
        // joins tables that references both playlist and songs separately
        1: {
          id: 1,
          playlist_id: 3,
          song_id: 13,
        },
        2: {
          id: 2,
          playlist_id: 3,
          song_id: 4,
        },
      },
      tagsJoins: {
        1: {
          // "Experimental" and "IDM" are both tags for the song where id is equal to 13
          id: 1,
          tagID: 2,
          songID: 13,
        },
        2: {
          id: 2,
          tagID: 1,
          songID: 13,
        },
      },
    },
    ui: {
      modal: false, // signup/login modal ui true/false
    },
    errors: {
      login: ["Incorrect username/password combination"],
    },
    session: {
      currentUserId: 3,
    },
  },




}
```

