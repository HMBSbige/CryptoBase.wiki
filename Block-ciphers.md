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

Property | Description
-|- 
Name | Human\-readable name of the cipher implementation.
IsSupported | Indicates whether this cipher implementation is supported on the current runtime/platform.
HardwareAcceleration | Indicates the level of hardware acceleration available for this cipher.

## Methods

Method | Description
-|- 
`void Dispose()` | Releases any unmanaged resources or pooled buffers held by the instance.
`static TSelf Create(in ReadOnlySpan<byte> key)` | Creates a new cipher instance initialized with the provided key bytes. The method takes a read\-only span of key material and returns a configured `TSelf` instance.
`VectorBuffer{16,32,64,128,256,512} Encrypt(scoped in VectorBuffer{16,32,64,128,256,512} source)` | Encrypts the provided input vector and returns an encrypted vector of the same size.
`VectorBuffer{16,32,64,128,256,512} Decrypt(scoped in VectorBuffer{16,32,64,128,256,512} source)` | Decrypts the provided input vector and returns a decrypted vector of the same size.

