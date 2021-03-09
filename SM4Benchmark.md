|               Method |     Max |     Mean |   Error |  StdDev | Ratio | Gen 0 | Gen 1 | Gen 2 | Allocated |
|--------------------- |-------- |---------:|--------:|--------:|------:|------:|------:|------:|----------:|
|  BouncyCastleEncrypt | 1000000 | 194.3 ms | 0.66 ms | 0.62 ms |  1.14 |     - |     - |     - |     432 B |
|              Encrypt | 1000000 | 169.8 ms | 0.49 ms | 0.46 ms |  1.00 |     - |     - |     - |     944 B |
|  BouncyCastleDecrypt | 1000000 | 194.5 ms | 0.84 ms | 0.74 ms |  1.15 |     - |     - |     - |     883 B |
|              Decrypt | 1000000 | 167.7 ms | 0.48 ms | 0.40 ms |  0.99 |     - |     - |     - |     576 B |
| BouncyCastleEncrypt4 | 1000000 | 778.7 ms | 2.40 ms | 2.24 ms |  4.59 |     - |     - |     - |     624 B |
|             Encrypt4 | 1000000 | 192.7 ms | 0.64 ms | 0.60 ms |  1.14 |     - |     - |     - |     576 B |