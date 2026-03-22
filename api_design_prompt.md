@SYSTEM_DESIGN.md System design. For REST API, format like: 

```
### 1. Create a Group Chat
POST `/v1/chats`
req header: bearer token
req body: `{ "name": "string", "participants": ["uid1", "uid2"] }`
res body: `{ "chat_id": "uuid" }`
```
For Web Socket, format like:
```
* `-> SEND_MSG`: `{ "chat_id": "uuid", "content": "text", "attachments": [], "created_at" }`
* `<- NEW_MSG`: `{ "chat_id": "uuid", "content": "text", "attachments": [], "created_at" }`
```