**1. Do not use a self calling temporary function to start an asynchronous operation.**

```c++
task<void> asyncMain() {
  bool value = false;

  [&value]() -> task<void> {
    printf("before %p\n", &value);
    co_await uvSleepAsync(50);
    printf("after %p\n", &value);
  }();

  co_await uvSleepAsync(100);
}
```

Despite the fact that `value` outlives the coroutine, address of the `value` variable at the second `printf` will not be what one would expect it to be. `std::function` is a temporary object here that is immediately called. It exists only up to the first `co_await` keyword invocation. After asynchronous operation was started, execution context of the `std::function` ends and the function and its captures are destroyed (coroutine local variables will still work as expected as they are stored on heap).

Instead, use `asyncpp::run()` function, which takes care about the proper lifecycle management of the passed function.

```c++
task<void> asyncMain() {
  bool value = false;

  asyncpp::run([&value]() -> task<void> {
    printf("before %p\n", &value);
    co_await uvSleepAsync(50);
    printf("after %p\n", &value);
  });

  co_await uvSleepAsync(100);
}
```