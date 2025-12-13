# Auth
POST api/sign
{
    "email": "",
    "password": ""
}

POST api/signup
{
    "email": "",
    "password": ""
}

# Chat
POST api/chat
{
    "type": "single",
    "user_id": 111
}

GET api/chat
Auth: <>

POST api/chat/:id/members
{
    "list": []
}

GET api/chat/:id/messages?last_id=xxx&&size=100
GET api/chat/:id/messages
RANGE: 101-200

POST api/chat/:id
{
    "content": "",
    "image": ""
}