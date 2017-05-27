### send_message

HTTP `[POST]` *endpoint*: `/api/v1/room/{room_id_or_name}/message`

```json
{
    "message": "str",
    "geo": "str(lat,lon)",
    "meta": {  # optional
        "images": []
    }
}
```