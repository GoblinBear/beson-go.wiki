## Types

- `UInt128` / `Int128`
- `UInt256` / `Int256`
- `UInt512` / `Int512`
- `UIntVar` / `IntVar`

## Initializes new data

```go
// unsigned integer
v1 := types.NewUInt128("18446744073709551618254", 10)
v2 := types.NewUInt256("18446744073709551618254", 10)
v3 := types.NewUInt512("18446744073709551618254", 10)
v4 := types.NewUIntVar("18446744073709551618254", 10, 32)

// signed integer
v5 := types.NewUInt128("-18446744073709551618254", 10)
v6 := types.NewUInt128("-18446744073709551618254", 10)
v7 := types.NewUInt128("-18446744073709551618254", 10)
v8 := types.NewUInt128("-18446744073709551618254", 10, 32)
```
## Get data value

Call method `Get()`
```go
v := types.NewUInt256(2)
data := v.Get()
```

## Set data value

Call method `Set()`
```go
newValue := []byte{ 
    208, 8, 0, 0, 0, 0, 0, 0, 232, 3, 0, 0, 0, 0, 0, 0,
    0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0 
}
v := types.NewUInt256(2)
v.Set(newValue)
```