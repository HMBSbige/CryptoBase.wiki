|                  Method | KeyLength |   Max |        Mean |    Error |   StdDev |  Ratio | RatioSD | Gen 0 | Gen 1 | Gen 2 | Allocated |
|------------------------ |---------- |------ |------------:|---------:|---------:|-------:|--------:|------:|------:|------:|----------:|
|     BouncyCastleEncrypt |        16 | 10000 |  1,273.0 us |  6.42 us |  5.69 us |  12.71 |    0.06 |     - |     - |     - |     761 B |
| SoftwareFallbackEncrypt |        16 | 10000 |  4,062.1 us | 13.40 us | 12.53 us |  40.56 |    0.14 |     - |     - |     - |      50 B |
|              X86Encrypt |        16 | 10000 |    100.2 us |  0.15 us |  0.14 us |   1.00 |    0.00 |     - |     - |     - |     352 B |
|          DefaultEncrypt |        16 | 10000 |    876.3 us |  6.45 us |  6.04 us |   8.74 |    0.05 |     - |     - |     - |     504 B |
|     BouncyCastleDecrypt |        16 | 10000 |  1,222.2 us |  3.13 us |  2.77 us |  12.20 |    0.03 |     - |     - |     - |     761 B |
| SoftwareFallbackDecrypt |        16 | 10000 | 11,887.0 us | 25.18 us | 22.33 us | 118.68 |    0.29 |     - |     - |     - |      52 B |
|              X86Decrypt |        16 | 10000 |    100.1 us |  0.21 us |  0.19 us |   1.00 |    0.00 |     - |     - |     - |     352 B |
|          DefaultDecrypt |        16 | 10000 |    855.5 us |  3.18 us |  2.97 us |   8.54 |    0.04 |     - |     - |     - |     504 B |
|                         |           |       |             |          |          |        |         |       |       |       |           |
|     BouncyCastleEncrypt |        24 | 10000 |  1,439.7 us |  3.91 us |  3.26 us |  13.21 |    0.04 |     - |     - |     - |     873 B |
| SoftwareFallbackEncrypt |        24 | 10000 |  4,851.6 us | 22.65 us | 21.19 us |  44.49 |    0.17 |     - |     - |     - |      50 B |
|              X86Encrypt |        24 | 10000 |    109.0 us |  0.19 us |  0.17 us |   1.00 |    0.00 |     - |     - |     - |     416 B |
|          DefaultEncrypt |        24 | 10000 |  1,023.8 us |  3.05 us |  2.86 us |   9.40 |    0.02 |     - |     - |     - |     521 B |
|     BouncyCastleDecrypt |        24 | 10000 |  1,399.5 us |  1.73 us |  1.35 us |  12.84 |    0.02 |     - |     - |     - |     873 B |
| SoftwareFallbackDecrypt |        24 | 10000 | 14,311.0 us | 49.51 us | 43.89 us | 131.30 |    0.35 |     - |     - |     - |      52 B |
|              X86Decrypt |        24 | 10000 |    108.7 us |  0.18 us |  0.15 us |   1.00 |    0.00 |     - |     - |     - |     416 B |
|          DefaultDecrypt |        24 | 10000 |    863.9 us |  2.54 us |  2.37 us |   7.93 |    0.02 |     - |     - |     - |     520 B |
|                         |           |       |             |          |          |        |         |       |       |       |           |
|     BouncyCastleEncrypt |        32 | 10000 |  1,627.3 us |  3.80 us |  3.17 us |  13.58 |    0.02 |     - |     - |     - |     985 B |
| SoftwareFallbackEncrypt |        32 | 10000 |  5,608.1 us | 12.52 us | 11.71 us |  46.81 |    0.12 |     - |     - |     - |      50 B |
|              X86Encrypt |        32 | 10000 |    119.8 us |  0.11 us |  0.10 us |   1.00 |    0.00 |     - |     - |     - |     480 B |
|          DefaultEncrypt |        32 | 10000 |    902.6 us |  3.84 us |  3.60 us |   7.54 |    0.03 |     - |     - |     - |     536 B |
|     BouncyCastleDecrypt |        32 | 10000 |  1,578.2 us |  3.18 us |  2.66 us |  13.17 |    0.02 |     - |     - |     - |     985 B |
| SoftwareFallbackDecrypt |        32 | 10000 | 16,687.5 us | 53.81 us | 50.33 us | 139.32 |    0.46 |     - |     - |     - |      57 B |
|              X86Decrypt |        32 | 10000 |    119.8 us |  0.33 us |  0.28 us |   1.00 |    0.00 |     - |     - |     - |     480 B |
|          DefaultDecrypt |        32 | 10000 |    885.9 us |  1.11 us |  0.98 us |   7.39 |    0.01 |     - |     - |     - |     536 B |