## Create 
```csharp
using IHash hash = DigestUtils.Create(DigestType type);
```
Supported:
```csharp
public enum DigestType
{
	Sm3,
	Md5,
	Sha1,
	Sha256,
	Sha384,
	Sha512
}
```
