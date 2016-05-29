Usage:
```cs
TipsiClient client = new TipsiClient("<USERNAME>", "<PASSWORD>")
client.login()

// now you can sync
client.sync(store_id, batchJson)

// or
client.sync_clear(store_id, batchJson)
```
