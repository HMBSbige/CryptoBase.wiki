## Create
### AES
```cs
IBlockCrypto ecb = AESUtils.CreateECB(ReadOnlySpan<byte> key);
IBlockCrypto cbc = AESUtils.CreateCBC(ReadOnlySpan<byte> key, ReadOnlySpan<byte> iv);
```
### SM4
```cs
IBlockCrypto ecb = new SM4Crypto(ReadOnlySpan<byte> key); //ECB
IBlockCrypto cbc = new CBCBlockMode(ecb, ReadOnlySpan<byte> iv); //CBC
```

### AES-XTS
```cs
IBlockCrypto aes-xts = BlockCryptoModeCreate.AesXts(ReadOnlySpan<byte> key1, ReadOnlySpan<byte> key2, ReadOnlySpan<byte> iv)
```

## Properties
Property|Description
-|-
Name|Name of the crypto
BlockSize|Block size of the crypto

## Methods
Method|Description
-|-
`void Encrypt(ReadOnlySpan<byte>, Span<byte>)`|Encrypt data
`void Decrypt(ReadOnlySpan<byte>, Span<byte>)`|Decrypt data
`void Reset()`|Reset the state
`void Dispose()`|Releases the resources