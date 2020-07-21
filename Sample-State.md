```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "TikTakLover",
        uploadedVideos: [94, 234],
        likedVideos: [20,42],
        likedComments: [39, 67],
        followedUsers: [12, 23, 14],
      },
      2: {
        id: 2,
        username: "Redbull21",
        uploadedVideos: [4, 54],
        likedVideos: [1, 4, 56],
        likedComments: [12, 14, 43],
        followedUsers: [8, 10, 25],
      },
      3: {
        id: 3,
        username: "HelloWorld12",
        uploadedVideos: [50, 51, 56, 89, 90],
        likedVideos: [4, 54],
        likedComments: [14, 76, 88],
        followedUsers: [2, 5, 34],
      },
    videos: {
      50: {
        id: 50,
        video_url: "https://www.youtube.com/watch?v=yQb1KFTN5EM",
        description: "Here's a cool video of my cat",
        uploader_id: 3,
        comments: [10, 12, 13, 15],
        viewCount: 35,      
      },
      56: {
        id: 56,
        video_url: "https://www.youtube.com/watch?v=yQb1KFTN5Qe",
        description: "Here's a cool video of my dog",
        uploader_id: 2,
        comments: [15, 19, 20, 25],
        viewCount: 100,      
      },
    },
    comments: {
      20: {
        id: 20,
        body: "wow so cool",
        author_id: 3,
        video_id: 3,  
      },
      25: {
        id: 25,
        body: "cool trick",
        author_id: 3,
        video_id: 20,  
      },
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect account or password"],
    loggedOut: ["Log in to TikTak"]
  },
  session: { currentUserId: 13 }
}
