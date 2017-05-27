## send_message

HTTP `[POST]` *endpoint*: `/api/v1/room/{room_id_or_name}/message`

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