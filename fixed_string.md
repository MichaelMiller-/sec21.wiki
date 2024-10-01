## fixed_string<span id="fixed_string"></span>

*#include [<sec21/fixed_string.h>](https://github.com/MichaelMiller-/sec21/blob/master/include/sec21/fixed_string.h)*

Compile-time string. Pretty useful as template parameter. 

### Example
```cpp
template <fixed_string Name, typename T>
struct anything { };

using foo_t = anything<"foo", int>;
```
