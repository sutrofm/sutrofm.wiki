```
GET /api/parties     # list active parties only.
results: [
{
    results: [
    {
        player: {
            playingTrack: {
                trackKey: "t12115149"
            }
        },
        people: [
        {
            display_name: "Mister Duck",
            id: "s123456"
        }
        ],
            id: "party_party_party",
            name: "party_party_party"
        }
    ]
}
]

GET /api/party/[id]
{
    results: {
        player: {
            playingTrack: {
                trackKey: "t30427314"
            }
        },
            people: [
                {
                    display_name: "Mister Duck",
                    id: "s123456"
                }
            ],
            id: "party_party_party",
            name: "party_party_party"
    }
}

POST /api/party/[id]/messages
{
    results: [
    {
        track_title: "Meow",
        track_key: "t30427314",
        track_artist: "Anamanaguchi",
        icon_url: "http://rdiodynimages3-a.akamaihd.net/?l=a2883953-2",
        timestamp: "2015-09-19T00:30:21.055793",
        track_url: "http://rdio.com/artist/Anamanaguchi/album/Endless_Fantasy/track/Meow/",
        message_type: "new_track"
    },
    {
        timestamp: "2015-09-19T00:38:22.778981",
        user_id: "s123456",
        message_type: "chat",
        text: "hi"
    },
    {
        timestamp: "2015-09-19T00:40:09.442562",
        user_id: "s123456",
        message_type: "chat",
        text: "favorited this track"
    },
    {
        timestamp: "2015-09-19T00:40:10.677499",
        user_id: "s123456",
        message_type: "chat",
        text: "voted to skip"
    }
    ]
}
```