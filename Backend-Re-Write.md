Currently we're using Firebase for communication and the backend is a Django server running on a AWS EC2 instance.

We're trying to move towards Redis + Django + Websockets running on an AWS EC2 instance.

Emily, Holly, Jacques, and Marek are working on that.


## API draft

```
GET /api/parties     # list active parties only.
[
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

GET /api/users
[
  {
    id: 1,
    firstName: 'Whatever',
    lastName: 'Johnson',
    iconUrl: 'http://...'
    rdioKey: 's420'
  },
  ...
]

```