The lasso library makes heavy use of the C++ Standard Library.
Hence, time is manipulated through
[`std::chrono`](https://en.cppreference.com/w/cpp/chrono).
In particular, its
[`high_resolution_clock`](https://en.cppreference.com/w/cpp/chrono/high_resolution_clock)
is used with the following aliases, which will appear throughout this
documentation:

```cpp
using high_resolution_clock = std::chrono::high_resolution_clock;
using hi_res_rep = std::chrono::high_resolution_clock::rep;
using hi_res_period = std::chrono::high_resolution_clock::period;
using high_resolution_duration = std::chrono::duration<hi_res_rep, hi_res_period>;
```