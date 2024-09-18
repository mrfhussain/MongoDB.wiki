## Common queries when using MongoDB Compass for Pernis
1. when checking if latest documents have been inserted with `measured_timestamp_utc`
```
{
  measured_timestamp_utc: {
    $gte: ISODate("2024-09-06T11:00:00.000Z")
  }
}
```

2. Deleting the last 2 hours of data in a collection
```
{
  "measured_timestamp_utc": {
    "$gte": new Date(Date.now() - 2 * 60 * 60 * 1000)
  }
}

# Then press the delete button and it will delete all entries 
```

## Querying with Arrays
```
{ 
	"metadata.name": {
		$in: ["UpwardFlexPrice",
        "DownwardFlexPrice"]
	},
	"values": {
    $elemMatch: {
      "value": { $ne: 0 }
    }
  }
}
```