## Create
You can use `StreamCryptoCreate.XXX` to create instance.
Example:
```csharp
IStreamCrypto crypto = StreamCryptoCreate.AesCtr(key, iv);
```

## Properties
Property|Description
-|-
Name|Name of the crypto

## Methods
Method|Description
-|-
`void Update(ReadOnlySpan<byte>, Span<byte>)`|Encrypt or decrypt the data
`void Reset()`|Reset the status
`void Dispose()`|Releases the resources