Currently we're using Firebase for communication and the backend is a Django server running on a AWS EC2 instance.

We're trying to move towards Redis + Django + Websockets running on an AWS EC2 instance.

Emily, Holly, Jacques, and Marek are working on that.

Note: all objects returned from GET requests come inside a 'results' field.

## API draft

```
GET /api/parties     # list active parties only.
{
  results:[
    {
      id: 1,
      partyType: enum
      currentTrack: {
          rdioKey: 't12456'
          position: 12000 
      },
      people: [{
       id: 1
       rdioKey: 's123',
       iconUrl: 'http://...',
       firstName: 'Bob'
      }],
      name: 'Awesome is Ok'
    }
  ],
  total: 1
]

GET /api/party/[id]
{
    id: '8r39028950483290w583',
    currentTrack: {
        rdioKey: 't123'
        position: 123000
    },
    people: [{
     id: 
     rdioKey: 's12',
     iconUrl: '',
     firstName: ''
    }],
    name: '',
    theme: 'Moose',
    queue: [{
        track: {rdioKey: 't123'},
        addedBy: {id: 1, rdioKey: 's123'},
        votes: {'up': 1, 'down': 1}
    }]
}

POST /api/party/[id]/messages
{
  'type': 'Chat'
  'message': 'ohai!',
}

GET /api/party/[id]/messages
[
{
    type: Chat,
    timestamp: datetime,
    user: {
        id: 1,
        rdioKey: 's123'
    },
    message: 'Hello Party people!'
},
{
    type: Favorite,
    timestamp: datetime,
    user: {
        id:
        rdioKey
    },
    track: {rdioKey}
},
{
    type: VoteToSkip,
    timestamp: datetime,
    user: {
        id:
        rdioKey
    },
    track: {rdioKey}
},
{
    type: PlayTrack,
    timestamp: datetime,
    track: {rdioKey}
},
]

GET /api/party/[id]/queue
[
  {
    'id': '594398504393405',
    'trackKey': 't123',
    'submitter': {
      id: 1,
      displayName: 'Joe Somebody',
      iconUrl: 'http://...'
      rdioKey: 's666'
    },
    'upvotes': [1, 2, 3] // User ids,
    'downvotes': [4, 5] // User ids,
    'timestamp': '2015-06-08T17:33:08.618882'
  },
  ...
]

POST /api/party/[id]/queue/add
{
  trackKey: 't123'
}
=>
{
  'success': True
  'id': '5894032859043'
}

POST /api/party/[id]/queue/remove
{
  id: 'itsaqueueentryid'
}
=>
{
  'success': True
}

GET /api/users
[
  {
    id: 1,
    displayName: 'Whatever',
    iconUrl: 'http://...'
    rdioKey: 's420'
  },
  ...
]

GET /api/user/[id]
{
    id: 1,
    displayName: 'Whatever',
    iconUrl: 'http://...'
    rdioKey: 's420'
}

POST /api/party/[id]/queue/upvote
{
  id: '594358943908534',
}
==>
{
  'success': True
}

POST /api/party/[id]/queue/downvote
{
  id: '594358943908534',
}
==>
{
  'success': True
}

POST /api/party/[id]/favorite
{
  trackKey: 't1234',
}
==>
{
  'success': True
}

POST /api/party/[id]/unfavorite
{
  trackKey: 't1234',
}
==>
{
  'success': True
}

POST /api/party/[id]/vote_to_skip
{}
==>
{
  'success': True
}

GET /api/ping
{}
```

##Broadcast Message Routing
Connect to
ws://sutro.fm/ws/parties/<party_name>
Send messages in JSON blob, route with `message_type`, payload in `data`
```
{
  'message_type': 'player'
  'data': {
    'trackKey': 't666',
    'trackPosition': 12
  }
}

{
  'message_type': 'chat',
  'data': {
    'type': 'message',
    'message': 'Wow i love this songer'
  }
}

{
  'message_type': 'party',
  'data': {
    'theme': 'Meow meow meow',
    'name': 'It's the Cat Party',
    'id': 'cat_party'
  }
}
```