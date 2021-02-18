|             Method |   Max |          Mean |      Error |     StdDev | Ratio | Gen 0 | Gen 1 | Gen 2 | Allocated |
|------------------- |------ |--------------:|-----------:|-----------:|------:|------:|------:|------:|----------:|
|          Increment |     1 |      25.33 ns |   0.032 ns |   0.027 ns |  1.00 |     - |     - |     - |         - |
|      IncrementUInt |     1 |      25.70 ns |   0.073 ns |   0.061 ns |  1.01 |     - |     - |     - |         - |
| IncrementIntUnsafe |     1 |      45.15 ns |   0.072 ns |   0.067 ns |  1.78 |     - |     - |     - |         - |
|    IncrementSource |     1 |      31.15 ns |   0.077 ns |   0.064 ns |  1.23 |     - |     - |     - |         - |
|                    |       |               |            |            |       |       |       |       |           |
|          Increment | 10000 | 229,857.44 ns | 712.237 ns | 631.380 ns |  1.00 |     - |     - |     - |         - |
|      IncrementUInt | 10000 | 235,545.87 ns | 964.612 ns | 855.104 ns |  1.02 |     - |     - |     - |         - |
| IncrementIntUnsafe | 10000 | 240,197.64 ns | 531.334 ns | 471.014 ns |  1.04 |     - |     - |     - |         - |
|    IncrementSource | 10000 | 293,917.83 ns | 998.961 ns | 834.178 ns |  1.28 |     - |     - |     - |         - |