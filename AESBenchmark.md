```
BenchmarkDotNet=v0.12.1, OS=Windows 10.0.19042
AMD Ryzen 9 3900X, 1 CPU, 24 logical and 12 physical cores
.NET Core SDK=5.0.103
  [Host]     : .NET Core 5.0.3 (CoreCLR 5.0.321.7212, CoreFX 5.0.321.7212), X64 RyuJIT
  DefaultJob : .NET Core 5.0.3 (CoreCLR 5.0.321.7212, CoreFX 5.0.321.7212), X64 RyuJIT
```

|              Method | KeyLength |   Max |        Mean |     Error |    StdDev |  Ratio | RatioSD | Gen 0 | Gen 1 | Gen 2 | Allocated |
|-------------------- |---------- |------ |------------:|----------:|----------:|-------:|--------:|------:|------:|------:|----------:|
| BouncyCastleEncrypt |        16 | 10000 |  1,315.5 us |   8.11 us |   7.19 us |  12.85 |    0.07 |     - |     - |     - |     761 B |
|         SlowEncrypt |        16 | 10000 |  4,176.3 us |  20.66 us |  18.31 us |  40.80 |    0.21 |     - |     - |     - |      50 B |
|         FastEncrypt |        16 | 10000 |    102.4 us |   0.33 us |   0.29 us |   1.00 |    0.00 |     - |     - |     - |     352 B |
|       NormalEncrypt |        16 | 10000 |    876.8 us |   7.16 us |   6.70 us |   8.57 |    0.08 |     - |     - |     - |     504 B |
| BouncyCastleDecrypt |        16 | 10000 |  1,250.1 us |   5.99 us |   5.00 us |  12.21 |    0.06 |     - |     - |     - |     761 B |
|         SlowDecrypt |        16 | 10000 | 12,184.1 us |  71.79 us |  63.64 us | 119.03 |    0.87 |     - |     - |     - |      52 B |
|         FastDecrypt |        16 | 10000 |    102.6 us |   0.61 us |   0.51 us |   1.00 |    0.01 |     - |     - |     - |     352 B |
|       NormalDecrypt |        16 | 10000 |    900.1 us |   6.73 us |   5.96 us |   8.79 |    0.06 |     - |     - |     - |     504 B |
|                     |           |       |             |           |           |        |         |       |       |       |           |
| BouncyCastleEncrypt |        24 | 10000 |  1,496.4 us |  14.02 us |  13.11 us |  13.39 |    0.14 |     - |     - |     - |     873 B |
|         SlowEncrypt |        24 | 10000 |  4,945.4 us |  24.46 us |  21.69 us |  44.27 |    0.28 |     - |     - |     - |      50 B |
|         FastEncrypt |        24 | 10000 |    111.7 us |   0.55 us |   0.46 us |   1.00 |    0.00 |     - |     - |     - |     416 B |
|       NormalEncrypt |        24 | 10000 |    892.0 us |   5.93 us |   5.26 us |   7.99 |    0.05 |     - |     - |     - |     520 B |
| BouncyCastleDecrypt |        24 | 10000 |  1,431.1 us |   5.91 us |   5.24 us |  12.81 |    0.07 |     - |     - |     - |     873 B |
|         SlowDecrypt |        24 | 10000 | 14,647.9 us | 100.09 us |  93.63 us | 131.23 |    1.14 |     - |     - |     - |      52 B |
|         FastDecrypt |        24 | 10000 |    111.7 us |   0.59 us |   0.53 us |   1.00 |    0.01 |     - |     - |     - |     416 B |
|       NormalDecrypt |        24 | 10000 |    894.4 us |  10.02 us |   9.37 us |   7.99 |    0.08 |     - |     - |     - |     520 B |
|                     |           |       |             |           |           |        |         |       |       |       |           |
| BouncyCastleEncrypt |        32 | 10000 |  1,667.5 us |   7.81 us |   6.52 us |  13.56 |    0.10 |     - |     - |     - |     985 B |
|         SlowEncrypt |        32 | 10000 |  5,786.3 us |  42.04 us |  39.33 us |  47.08 |    0.50 |     - |     - |     - |      50 B |
|         FastEncrypt |        32 | 10000 |    122.9 us |   0.80 us |   0.67 us |   1.00 |    0.00 |     - |     - |     - |     480 B |
|       NormalEncrypt |        32 | 10000 |    896.8 us |   5.93 us |   5.55 us |   7.29 |    0.05 |     - |     - |     - |     536 B |
| BouncyCastleDecrypt |        32 | 10000 |  1,621.2 us |   7.47 us |   6.62 us |  13.18 |    0.07 |     - |     - |     - |     985 B |
|         SlowDecrypt |        32 | 10000 | 17,150.1 us | 119.89 us | 112.14 us | 139.60 |    1.43 |     - |     - |     - |      57 B |
|         FastDecrypt |        32 | 10000 |    123.4 us |   1.43 us |   1.34 us |   1.00 |    0.01 |     - |     - |     - |     480 B |
|       NormalDecrypt |        32 | 10000 |    917.9 us |   6.31 us |   5.27 us |   7.47 |    0.07 |     - |     - |     - |     536 B |