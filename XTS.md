## Create
### XTS
```cs
using IBlockCrypto dataCrypto = AesCrypto.CreateCore(key1);
using IBlockCrypto tweakCrypto = AesCrypto.CreateCore(key2);
IBlockModeOneShot aesxts = new XtsMode(dataCrypto, tweakCrypto);
```

### Convert data unit sequence number to IV
```cs
XtsMode.GetIv(iv, dataUnitSeqNumber)
```