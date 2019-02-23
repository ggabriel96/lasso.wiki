The lasso library makes heavy use of the C++ Standard Library and intends
to be as portable as possible. As a result, time is manipulated through the
[`std::chrono`](https://en.cppreference.com/w/cpp/chrono) library.
In particular, its
[`high_resolution_clock`](https://en.cppreference.com/w/cpp/chrono/high_resolution_clock)
is heavily used with the following aliases, which will appear throughout this
documentation:

```cpp
using high_resolution_clock = std::chrono::high_resolution_clock;
using hi_res_rep = std::chrono::high_resolution_clock::rep;
using hi_res_period = std::chrono::high_resolution_clock::period;
using high_resolution_duration = std::chrono::duration<hi_res_rep, hi_res_period>;
```