Currently we're using Firebase for communication and the backend is a Django server running on a AWS EC2 instance.

We're trying to move towards Redis + Django + Websockets running on an AWS EC2 instance.

Emily, Holly, Jacques, and Marek are working on that.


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

GET /api/parties/[id]
{
    id: 1,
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

GET /api/parties/[id]/messages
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

GET /api/parties/[id]/queue
[
  {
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

POST /api/party/[id]/enqueue
{
  trackKey: 't123'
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