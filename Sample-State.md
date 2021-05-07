[Home](https://github.com/tfraczak/accord/wiki/) | [MVP-List](https://github.com/tfraczak/accord/wiki/MVP-List) | [Schema](https://github.com/tfraczak/accord/wiki/Schema) | Sample State | [Backend Routes](https://github.com/tfraczak/accord/wiki/Backend-Routes) | [Frontend Routes](https://github.com/tfraczak/accord/wiki/Frontend-Routes)

---
# Sample State

```js
{
    entities: {
        users: {
            1: {
                id: 1,
                email: "teddy@mail.com",
                username: "oilslickJr",
                usernameId: "1216",
                avatarUrl: "https://bit.ly/2RtYdHN",
            },
            2: {
                id: 2,
                email: "tim@mail.com",
                username: "oilslick",
                usernameId: "1029",
                avatarUrl: "https://bit.ly/3eRlZ8V",
            },
            3: {
                id: 3,
                email: "pans@cats.com",
                username: "kitty",
                usernameId: "4107",
                avatarUrl: "https://bit.ly/3nM4Hho",
            },
        },
        servers: {
            11: {
                id: 11,
                name: "Naps R' Us",
                imageUrl: "https://bit.ly/3eRYgoY",
                ownerId: 1,
            },
            12: {
                id: 12,
                name: "giv me tuna",
                imageUrl: "https://bit.ly/2QSgrCU",
                ownerId: 3,
            },
            13: {
                id: 13,
                name: "KAHOOTS ALL DAY",
                imagUrl: "https://bit.ly/3nMG6ZT",
                ownerId: 2,
            },
        },
        channels: {
            21: {
                id: 21,
                name: "naps",
                type: "Text",
                serverId: 11,
            },
            22: {
                id: 22,
                name: "tuna",
                type: "Text",
                serverId: 12,
            },
            23: {
                id: 23,
                name: "wow-raids",
                type: "Text",
                serverId: 235,
            },
        },
        conversations: {
            31: {
                id: 31,
            },
            32: {
                id: 32,
            },
            33: {
                id: 33,
            },
        },
        memberships: {
            41: {
                id: 41,
                userId: 1,
                localUsername: "Nap Champion",
                joinableId: 11,
                joinableType: "Server",
            },
            42: {
                id: 42,
                userId: 1,
                localUsername: "teddums",
                joinableId: 13,
                joinableType: "Server",
            },
            43: {
                id: 43,
                userId: 34,
                localUsername: "fraczles",
                joinableId: 345,
                joinableType: "Conversation",
            },
        },
        messages: {
            51: {
                id: 51,
                body: "for anything prior to es5, the best way to do inherits is with a surrogate...",
                authorId: 1,
                messageableId: 98,
                messageableType: "Conversation",
                createdAt: "2020-12-17",
            },
            52: {
                id: 52,
                body: "who's down for some chinese takeout tonight???",
                authorId: 346,
                messageableId: 122,
                messageableType: "Channel",
                createdAt: "2019-09-12",
            },
            53: {
                id: 53,
                body: "...",
                authorId: 3,
                messageableId: 416,
                messageableType: "Channel",
                createdAt: "2015-10-02",
            },
        },
        roles: {
            41: {
                id: 41,
                userId: 1,
                ord: 1,
                roleableId: 11,
                roleableType: "Server",
            },
            42: {
                id: 42,
                userId: 1,
                ord: 2,
                roleableId: 13,
                roleableType: "Server",
            },
            43: {
                id: 43,
                userId: 34,
                ord: 2,
                roleableId: 345,
                roleableType: "Conversation",
            },
        },
        userRelationships: {
            61: {
                id: 61,
                initiatorId: 1,
                receiverId: 3,
                relation: "Friend",
            },
            62: {
                id: 62,
                initiatorId: 3,
                receiverId: 2,
                relation: "Block",
            },
            63: {
                id: 63,
                initiatorId: 3,
                receiverId: 364,
                relation: "Block",
            },
        },
        mentions: {
            71: {
                id: 71,
                mentionerId: 2,
                mentioneeId: 1,
                messageId: 768,
            },
            72: {
                id: 72,
                mentionerId: 2,
                mentioneeId: 1,
                messageId: 435,
            },
            73: {
                id: 73,
                mentionerId: 2,
                mentioneeId: 3,
                messageId: 325,
            },
        },
    },
    session:{
        currentUserId: 2,
    },
    ui: {
        loading: true/false,
        modal: userSettings/serverSettings/...etc, // falsey or "" if no modal is open
    },
    errors: {
        login: ["Login or password is invalid"],
        signup: ["Email is already registered", "Too many users have this username, please try another"],
        message: ["This message has failed to send"],
    },
}
```
