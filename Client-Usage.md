# Sample

Usage:
```cs
TipsiClient client = new TipsiClient("<USERNAME>", "<PASSWORD>")
client.login()

// now you can sync
client.sync(batchJson)

// or
client.sync_clear(batchJson)
```
