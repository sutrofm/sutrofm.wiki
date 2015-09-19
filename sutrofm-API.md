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

{
    results: [
    {
        timestamp: "2015-09-19T00:45:30.632341",
        downvotes: [ ],
        queue_entry_id: "0df9dd4fabaa48c297b5f724b6b510e9",
        track_key: "t1268548",
        user_key: "s123456",
        submitter: {
            display_name: "Mister Duck",
            user_url: "http://rdio.com/people/superemily/",
            last_check_in: "2015-09-18T21:59:07.047401",
            rdio_key: "s123456",
            is_online: true,
            id: "s123456",
            icon: "http://rdiodynimages0-a.akamaihd.net/?l=s971822-1"
        },
            upvotes: [
                "s123456"
            ]
        },
        {
            timestamp: "2015-09-19T00:45:25.969389",
            downvotes: [ ],
            queue_entry_id: "015d87dc12f74242a4c9fd3b2f94fc05",
            track_key: "t42104801",
            user_key: "s123456",
            submitter: {
                display_name: "Mister Duck",
                user_url: "http://rdio.com/people/mister_duck/",
                last_check_in: "2015-09-18T21:59:07.047401",
                rdio_key: "s123456",
                is_online: true,
                id: "s123456",
                icon: "http://rdiodynimages0-a.akamaihd.net/?l=s123456-1"
            },
            upvotes: [
                "s123456"
            ]
        }
    ]
}
```