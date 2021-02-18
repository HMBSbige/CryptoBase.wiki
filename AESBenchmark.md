|                  Method | KeyLength |   Max |        Mean |    Error |   StdDev |  Ratio | RatioSD | Gen 0 | Gen 1 | Gen 2 | Allocated |
|------------------------ |---------- |------ |------------:|---------:|---------:|-------:|--------:|------:|------:|------:|----------:|
|     BouncyCastleEncrypt |        16 | 10000 |  1,264.5 us |  4.21 us |  3.51 us |  12.55 |    0.07 |     - |     - |     - |     761 B |
| SoftwareFallbackEncrypt |        16 | 10000 |  4,116.7 us | 36.26 us | 32.14 us |  40.86 |    0.44 |     - |     - |     - |      50 B |
|              X86Encrypt |        16 | 10000 |    100.7 us |  0.66 us |  0.58 us |   1.00 |    0.00 |     - |     - |     - |     352 B |
|          DefaultEncrypt |        16 | 10000 |    881.3 us |  5.29 us |  4.69 us |   8.75 |    0.03 |     - |     - |     - |     504 B |
|     BouncyCastleDecrypt |        16 | 10000 |  1,239.5 us |  5.56 us |  4.93 us |  12.30 |    0.09 |     - |     - |     - |     761 B |
| SoftwareFallbackDecrypt |        16 | 10000 | 11,949.8 us | 59.77 us | 55.91 us | 118.62 |    0.61 |     - |     - |     - |      52 B |
|              X86Decrypt |        16 | 10000 |    100.6 us |  0.46 us |  0.41 us |   1.00 |    0.01 |     - |     - |     - |     352 B |
|          DefaultDecrypt |        16 | 10000 |    905.0 us |  5.26 us |  4.66 us |   8.98 |    0.07 |     - |     - |     - |     504 B |
|                         |           |       |             |          |          |        |         |       |       |       |           |
|     BouncyCastleEncrypt |        24 | 10000 |  1,449.6 us |  9.19 us |  8.15 us |  13.28 |    0.10 |     - |     - |     - |     873 B |
| SoftwareFallbackEncrypt |        24 | 10000 |  4,875.9 us | 32.69 us | 30.58 us |  44.68 |    0.31 |     - |     - |     - |      50 B |
|              X86Encrypt |        24 | 10000 |    109.2 us |  0.41 us |  0.34 us |   1.00 |    0.00 |     - |     - |     - |     416 B |
|          DefaultEncrypt |        24 | 10000 |    886.5 us |  6.55 us |  5.80 us |   8.13 |    0.06 |     - |     - |     - |     522 B |
|     BouncyCastleDecrypt |        24 | 10000 |  1,415.5 us |  8.43 us |  7.04 us |  12.97 |    0.08 |     - |     - |     - |     873 B |
| SoftwareFallbackDecrypt |        24 | 10000 | 14,328.7 us | 60.47 us | 56.56 us | 131.26 |    0.80 |     - |     - |     - |      52 B |
|              X86Decrypt |        24 | 10000 |    109.6 us |  0.47 us |  0.41 us |   1.00 |    0.00 |     - |     - |     - |     416 B |
|          DefaultDecrypt |        24 | 10000 |    857.7 us |  2.56 us |  2.27 us |   7.85 |    0.03 |     - |     - |     - |     520 B |
|                         |           |       |             |          |          |        |         |       |       |       |           |
|     BouncyCastleEncrypt |        32 | 10000 |  1,632.2 us |  6.36 us |  5.64 us |  13.45 |    0.11 |     - |     - |     - |     985 B |
| SoftwareFallbackEncrypt |        32 | 10000 |  5,612.4 us | 23.00 us | 21.52 us |  46.21 |    0.38 |     - |     - |     - |      50 B |
|              X86Encrypt |        32 | 10000 |    121.4 us |  0.99 us |  0.93 us |   1.00 |    0.00 |     - |     - |     - |     480 B |
|          DefaultEncrypt |        32 | 10000 |    933.0 us |  3.46 us |  2.89 us |   7.69 |    0.06 |     - |     - |     - |     536 B |
|     BouncyCastleDecrypt |        32 | 10000 |  1,580.7 us |  6.78 us |  6.35 us |  13.02 |    0.12 |     - |     - |     - |     985 B |
| SoftwareFallbackDecrypt |        32 | 10000 | 16,685.7 us | 89.08 us | 78.97 us | 137.47 |    1.26 |     - |     - |     - |      57 B |
|              X86Decrypt |        32 | 10000 |    120.1 us |  1.04 us |  0.92 us |   0.99 |    0.01 |     - |     - |     - |     480 B |
|          DefaultDecrypt |        32 | 10000 |    878.5 us |  4.39 us |  3.90 us |   7.24 |    0.06 |     - |     - |     - |     536 B |