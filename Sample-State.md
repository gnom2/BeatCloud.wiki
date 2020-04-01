![](https://i.imgur.com/0C6NlVu.jpg)

## Sample State
```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                    username: "gnomee",
                    email: "gnomee@gmail.com",
                    imageUrl: "http://www.gnomeemusic.com/profile"
                    ownedTrackIds: [24, 31],
                    ownedCommentIds: [1],
                    tracksLikeIds: [3]
            },
            2: {
                id: 2,
                    username: "arminvbuuren",
                    email: "armin@astateoftrance.com",
                    imageUrl: "http://www.astateoftrance.com/armin/profile"
                    ownedTrackIds: [7, 12, 29],
                    ownedCommentIds: [2, 11],
                    tracksLikeIds: [6, 24, 26]
            },
            3: {
                id: 3,
                    username: "abovenbeyond",
                    email: "anb@anjunabeats.com",
                    imageUrl: "http://www.anjunabeats.com/anb/profile"
                    ownedTrackIds: [3, 8, 14],
                    ownedCommentIds: [3, 17, 25],
                    tracksLikeIds: [2, 29]
            }
        },
        tracks: {
            3: {
                id: 3,
                    title: "Blue Monday",
                    genre: "Progressive Trance",
                    description: "Above & Beyond's twist on New Order’s iconic single from 1983: ‘Blue Monday’.",
                    imageUrl: "https://d1rgjmn2wmqeif.cloudfront.net/r/g/158968.jpg",
                    artistId: 3,
                    commentIds: [1],
                    likeIds: [4]
            },
            17: {
                id: 17,
                    title: "We Won't Be Alone",
                    genre: "Drum & Bass",
                    description: "First song on Monstercat’s album 024 – Vanguard.",
                    imageUrl: "https://t2.genius.com/unsafe/220x0/https%3A%2F%2Fimages.genius.com%2F631b18606f0b42c11bc479a73d5e5ab9.1000x1000x1.jpg",
                    artistId: 16,
                    commentIds: [2],
                    likeIds: [14, 19]
            },
            24: {
                id: 24,
                    title: "Harmonic Voltage",
                    genre: "Progressive",
                    description: "Remake of Animusic's Harmonic Voltage",
                    imageUrl: "",
                    artistId: 1,
                    commentIds: [],
                    likeIds: [11]
            },
            29: {
                id: 29,
                    title: "Communication",
                    genre: "Trance",
                    description: "When trance was at its peak, it was the simple but effective piece of piano in 'Communication' that shattered the 1999 dancefloors. ",
                    imageUrl: "https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcRCS74lAT8KFwUe2t07RaPpnvY-o5_9_yQdXKPrbneO16MCewRc&usqp=CAU",
                    artistId: 2,
                    commentIds: [3],
                    likeIds: [2, 5]
            }
        },
        comments: {
            1: {
                id: 1,
                    authorId: 1,
                    trackId: 3,
                    body: "I love this track!"
            },
            2: {
                id: 2,
                    authorId: 2,
                    trackId: 17,
                    body: "So much energy! What a great track."
            },
            3: {
                id: 3,
                    authorId: 3,
                    trackId: 29,
                    body: "Classic from the legend himself!"
            }
        }
        likes: {
            4: {
                id: 4,
                    userId: 1,
                    trackId: 3
            },
            5: {
                id: 5,
                    userId: 3,
                    trackId: 29
            },
            11: {
                id: 11,
                    userId: 2,
                    trackId: 24
            }

        }
    },
    ui: {
        loading: true / false,
        modal: null
    },
    errors: {
        login: ["Incorrect username/password combination"],
        trackErrors: ["Track title cannot be blank"],
        commentErrors: ["Comment body cannot be blank"]
    },
    session: { 
        currentUserId: 1
    }
}
```