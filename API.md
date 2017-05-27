## send_message

HTTP `[POST]` *endpoint*: `/api/v1/chat/{room+or_user_id}/message`

```json
{
    "message": "str",
    "important": "bool",
    "geo": "str(lat,lon)",
    "meta": {  # optional
        "images": []
    }
}
```

### DB:
- message
- important
- geo
- meta
  - images
- from
- to