TODO : indicate how the party is represented in Firebase

TODO : indicate how we're planning on having different party types

What the data looks like in Firebase. Bolded fields are new ones (to be added or recently added)
- people
    - [RDIO_USER_KEY]
        - fullName
        - icon
        - id
        - isOnline
        - **region**

- queue
    - [FIREBASE_TRACK_KEY]
        - id
        - timestamp (ex: "2015-05-15T17:23:48.341Z")
        - trackKey (Rdio track key)
        - userKey (Rdio user key)
        - **regions** (value is a comma separated string of streamable regions)
        - votes
            - [RDIO_USER_KEY] (Value is a string for the vote type. ex: "dislike")