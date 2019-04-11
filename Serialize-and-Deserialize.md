- `Serialize()`
- `Deserialize()`

```go
v1 := types.NewUInt256("256848659713813", 10)
ser := beson.Serialize(v1)
data, anchor := beson.Deserialize(ser, 0)
```