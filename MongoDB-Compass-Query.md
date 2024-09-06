## Common queries when using MongoDB Compass for Pernis
1. when checking if latest documents have been inserted with `measured_timestamp_utc`
```
{
  measured_timestamp_utc: {
    $gte: ISODate("2024-09-06T11:00:00.000Z")
  }
}
```