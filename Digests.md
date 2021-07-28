## Create 
```csharp
IHash hasher = DigestUtils.Create(DigestType type);
```

## DigestType
Supported:
```csharp
public enum DigestType
{
    Sm3,
    Md5,
    Sha1,
    Sha256,
    Sha384,
    Sha512,
    Crc32,
    Crc32C
}
```

## Properties
Property|Description
-|-
Name|Name of the digest
Length|Output length of the digest
BlockSize|Block size of the digest

## Methods
Method|Description
-|-
`void UpdateFinal(ReadOnlySpan<byte>, Span<byte>)`|Update the status, get the hash value and reset the status
`void Update(ReadOnlySpan<byte>)`|Update the status
`void GetHash(Span<byte>)`|Get the hash value
`void Reset()`|Reset the digest status
`void Dispose()`|Releases the resources