## Usage
### Stream cipher
```csharp
IStreamCrypto crypto = StreamCryptoCreate.AesCtr(key, iv);

crypto.Update(input, output);

crypto.Reset();

crypto.Dispose();
```

### AEAD cipher
```csharp
IAEADCrypto crypto = AEADCryptoCreate.ChaCha20Poly1305(key);

crypto.Encrypt(nonce, plain, cipher, tag, associatedData);

crypto.Decrypt(nonce, cipher, tag, plain, associatedData);

crypto.Dispose();
```