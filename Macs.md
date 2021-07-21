## Create
### Ghash
```csharp
IMac mac = GHashUtils.Create(ReadOnlySpan<byte> key);
```
### HMAC
```csharp
IMac mac = HmacUtils.Create(DigestType type, ReadOnlySpan<byte> key);
```
[DigestType](https://github.com/HMBSbige/CryptoBase/wiki/Digests#digesttype)

### Poly1305
```csharp
IMac mac = Poly1305Utils.Create(ReadOnlySpan<byte> key);
```

## Properties
Property|Description
-|-
Name|Name of the MAC
Length|Output length of the MAC

## Methods
Method|Description
-|-
`void Update(ReadOnlySpan<byte>)`|Update the status
`void GetMac(Span<byte>)`|Get the hash value and reset the status
`void Reset()`|Reset the status
`void Dispose()`|Releases the resources