The lasso library makes heavy use of the C++ Standard Library.
Hence, time is manipulated through
[`std::chrono`](https://en.cppreference.com/w/cpp/chrono).
In particular, its
[`steady_clock`](https://en.cppreference.com/w/cpp/chrono/steady_clock)
is used with the following aliases, which will appear throughout this
documentation:

```cpp
using clock = std::chrono::steady_clock;
using duration = std::chrono::duration<clock::rep, clock::period>;
```

To also guarantee the resolution of the clock is greater (smaller ticks)
than milliseconds, `lasso.h` contains the following static assert, which you
might want to comment out if absolutely needed:

```cpp
static_assert(lasso::clock::period::den > std::milli::den);
```