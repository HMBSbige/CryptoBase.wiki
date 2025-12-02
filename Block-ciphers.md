## Create
### AES
```cs
IBlock16Cipher<AesCipher> cipher = AesCipher.Create(key);
```
### SM4
```cs
IBlock16Cipher<Sm4Cipher> cipher = Sm4Cipher.Create(key);
```

## Properties
Property|Description
-|-
Name|Name of the crypto
BlockSize|block size (bytes)

## Methods
Method|Description
-|-
`void Encrypt(ReadOnlySpan<byte>, Span<byte>)`|Encrypt a block
`void Decrypt(ReadOnlySpan<byte>, Span<byte>)`|Decrypt a block
`void Dispose()`|Releases the resources