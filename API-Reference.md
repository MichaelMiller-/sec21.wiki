Alphabetical list
- [all_of / any_of](#all_of-any_of)
- [arity](#arity)
- [array_qvm_vec_traits](#array_qvm_vec_traits)
- [bit_pattern](#bit_pattern)
- [blob](#blob)
- [concat](#concat)
- [expects](#expects)
- [fixed_string](#fixed_string)
- [for_each_adjacent](#for_each_adjacent)
- [for_each_chunk](#for_each_chunk)
- [for_each_indexed](#for_each_indexed)
- [json_serializer](#json_serializer)
- [overloaded](#overloaded)
- [scope_guard](#scope_guard)
- [split_if](#split_if)
- [strong_type](#strong_type)
- [to_array](#to_array)
- [transform](#transform)
- [transform_if](#transform_if)
- [validate](#validate)
- [zip](#zip)

--------------
## all_of / any_of<span id="all_of-any_of"></span>

*#include [<sec21/all_of.h>](https://github.com/MichaelMiller-/sec21/blob/master/include/sec21/all_of.h)* <br/>
*#include [<sec21/any_of.h>](https://github.com/MichaelMiller-/sec21/blob/master/include/sec21/any_of.h)*

Zero overhead syntax helper which also works with lambdas.

### Example
```c++
int x{10};
int y{50};
int z{99};

if (all_of{x, y, z} < 100) {
   // do something
}

auto lambda1 = [](auto e){ return e < 100; };
auto lambda2 = [](auto e){ return e > 5; };
auto lambda3 = [](auto e){ return e > 10; };

auto func = all_of{lambda1, lambda2, lambda3};

if (func(16)) {
   // do something
}
```

Those classes could also be used in a compile-time context.
### Example
```c++
static_assert(all_of{10, 50, 99} < 100); 
```

--------------
## arity<span id="arity"></span>

*#include [<sec21/arity.h>](https://github.com/MichaelMiller-/sec21/blob/master/include/sec21/arity.h)*

Count the number of arguments of any given callable, including generic lambdas and generic function objects.

### Example
```c++
// plan function
void func(int, int);
static_assert(arity(func) == 2);

// function object
struct binary_functor {
   template <typename T, typename U>
   void operator()(T, U) {}
};
static_assert(arity(binary_functor{}) == 2);

// generic lambda
const auto l3 = [](auto, auto, auto) {};
static_assert(arity(l3) == 3);
```
--------------
## array_qvm_vec_traits<span id="array_qvm_vec_traits"></span>

*#include [<sec21/array_qvm_vec_traits.h>](https://github.com/MichaelMiller-/sec21/blob/master/include/sec21/array_qvm_vec_traits.h)*

In this header is a [vec_traits](https://www.boost.org/doc/libs/1_84_0/libs/qvm/doc/html/index.html#vec_traits) specialization that allows [Boost QVM](https://www.boost.org/doc/libs/1_84_0/libs/qvm/doc/html/index.html) functions to operate directly on arrays of type std::array.

--------------
## bit_pattern<span id="bit_pattern"></span>

*#include [<sec21/bit_pattern.h>](https://github.com/MichaelMiller-/sec21/blob/master/include/sec21/bit_pattern.h)*

Matches the bits via a pattern. The letter **x** represents a placeholder.

### Example
```c++
static_assert(0b1101010u == bit_pattern("11xxx10"));
```

--------------
## blob<span id="blob"></span>

*#include [<sec21/blob.h>](https://github.com/MichaelMiller-/sec21/blob/master/include/sec21/blob.h)*

This class represents any type as a [memory blob](https://en.wikipedia.org/wiki/Object_storage).   

### Example
```c++
struct foo
{
   int x{0};
   int y{0};
   double d{};
   float f{};
   std::array<int, 8> a{};
};

foo obj{17, 42, 3.14, 4.2f, {1, 2, 4, 5, 6, 7, 8, 9}};
// store object in a blob
auto mem = blob{obj};
// restore object of type 'foo' from the memory blob
foo result = mem;
// or simply retrieve the first integer
int i = mem;  // i == 17
```

--------------
## concat<span id="concat"></span>

*#include [<sec21/concat.h>](https://github.com/MichaelMiller-/sec21/blob/master/include/sec21/concat.h)*

Joins string-convertible objects into one string. There are overloads for std::tuple and variadic template parameters. It is also possible to specify the delimiter between the objects.

```cpp
auto input = std::make_tuple("foo", "bar", "baz");
auto result = concat(input, "+++");  // == "foo+++bar+++baz");
```

--------------
## expects<span id="expects"></span>

*#include [<sec21/expects.h>](https://github.com/MichaelMiller-/sec21/blob/master/include/sec21/expects.h)*

A simple one-liner that provides general error handling. If the condition evaluates to false, a centrally defined action is executed with the passed text.

```cpp
// if the condition is false a std::runtime_error is thrown
expects([=]{ return value > 23; }, "value has to be greater than 23");
```

--------------
## fixed_string<span id="fixed_string"></span>

*#include [<sec21/fixed_string.h>](https://github.com/MichaelMiller-/sec21/blob/master/include/sec21/fixed_string.h)*

Compile-time string. Pretty useful as template parameter. 

### Example
```cpp
template <fixed_string Name, typename T>
struct anything { };

using foo_t = anything<"foo", int>;
```

--------------
## for_each_adjacent<span id="for_each_adjacent"></span>

*#include [<sec21/for_each_adjacent.h>](https://github.com/MichaelMiller-/sec21/blob/master/include/sec21/for_each_adjacent.h)*

Apply a function for two consecutive elements in a sequence.

```cpp
auto input = std::vector{ 1, 2, 3, 4, 5, 6, 7, 8 };
for_each_adjacent(input, [](auto x, auto y){ std::cout << "x: " << x << " y: " << y << std::endl; });

// output:
// x: 1 y: 2  
// x: 2 y: 3  
// x: 3 y: 4
// x: 4 y: 5
// x: 5 y: 6
// x: 6 y: 7
// x: 7 y: 8
```

--------------
## for_each_chunk<span id="for_each_chunk"></span>

*#include [<sec21/for_each_chunk.h>](https://github.com/MichaelMiller-/sec21/blob/master/include/sec21/for_each_chunk.h)*

Apply a function to every chunk in a range.

```cpp
auto input = std::vector{ 1, 2, 3, 4, 5, 6, 7, 8 };
for_each_chunk<2>(input, [](auto x, auto y){ std::cout << "x: " << x << " y: " << y << std::endl; });

// output:
// x: 1 y: 2  
// x: 3 y: 4  
// x: 5 y: 6  
// x: 7 y: 8  
```


--------------
## for_each_indexed<span id="for_each_indexed"></span>

*#include [<sec21/for_each_indexed.h>](https://github.com/MichaelMiller-/sec21/blob/master/include/sec21/for_each_indexed.h)*

Executes the passed function per element with the associated index. There is another overload where the start index can be specified.

```c++
auto input = std::vector{ 4, 3, 2, 1 };
for_each_indexed(
   begin(input), 
   end(input), 
   [](auto index, auto value) { std::cout << "i: " << index << " v: " << value << std::endl; });

// output:
// i: 0 v: 4  
// i: 1 v: 3  
// i: 2 v: 2  
// i: 3 v: 1  
```

--------------
## several JSON serializer<span id="json_serializer"></span>

*#include [<sec21/json_serializer_array.h>](https://github.com/MichaelMiller-/sec21/blob/master/include/sec21/json_serializer_array.h)*  
*#include [<sec21/json_serializer_optional.h>](https://github.com/MichaelMiller-/sec21/blob/master/include/sec21/json_serializer_optional.h)*  
*#include [<sec21/json_serializer_uuid.h>](https://github.com/MichaelMiller-/sec21/blob/master/include/sec21/json_serializer_uuid.h)*  
*#include [<sec21/json_serializer_variant.h>](https://github.com/MichaelMiller-/sec21/blob/master/include/sec21/json_serializer_variant.h)*  

Several [template specialization](https://github.com/nlohmann/json#how-do-i-convert-third-party-types) for [nlohmann/json](https://github.com/nlohmann/json). 




--------------
## overloaded<span id="overloaded"></span>

*#include [<sec21/overloaded.h>](https://github.com/MichaelMiller-/sec21/blob/master/include/sec21/overloaded.h)*

Famous std::visit helper: [https://en.cppreference.com/w/cpp/utility/variant/visit](https://en.cppreference.com/w/cpp/utility/variant/visit).


--------------
## scope_guard<span id="scope_guard"></span>

*#include [<sec21/scope_guard.h>](https://github.com/MichaelMiller-/sec21/blob/master/include/sec21/scope_guard.h)*

General-purpose scope guard intended to call its exit function when a scope is exited. 

This will possible be replaced with https://en.cppreference.com/w/cpp/experimental/lib_extensions_3.  


--------------
## split_if<span id="split_if"></span>

*#include [<sec21/split_if.h>](https://github.com/MichaelMiller-/sec21/blob/master/include/sec21/split_if.h)*

Divides the elements in a range, defined by [first, last], into two destination ranges depending on a predicate. If the predicate is true then the current element is appended to the first destination range, otherwise to the second.

### Example
```c++
std::vector in{1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
std::vector<int> result1{};
std::vector<int> result2{};

split_if(begin(in), end(in), back_inserter(result1), back_inserter(result2), [](auto i) { return i < 5; });

// result1  == { 1, 2, 3, 4 }; 
// result2  == { 5, 6, 7, 8, 9, 10 }; 
```

--------------
## to_array<span id="to_array"></span>

*#include [<sec21/to_array.h>](https://github.com/MichaelMiller-/sec21/blob/master/include/sec21/to_array.h)*

Transforms any given std::tuple<Ts...> into a std::array. 

```c++
auto input = std::make_tuple(1, 2, 3, 4.44f, 5.55, "string");
auto result = to_array(input, [](auto v) {
  std::stringstream ss;
  ss << "v: " << v;
  return ss.str();
});

// result is std::array<std::string, 6>{  "v: 1", "v: 2", "v: 3", "v: 4.44", "v: 5.55", "v: string" }; 
```

--------------
## strong_type<span id="strong_type"></span>

*#include [<sec21/strong_type.h>](https://github.com/MichaelMiller-/sec21/blob/master/include/sec21/strong_type.h)*

The static typing of the programming language C ++ allows you to design types that exactly meet the specified requirements. Due to the [policy-based design](https://en.wikipedia.org/wiki/Modern_C%2B%2B_Design#Policy-based_design) of 'strong_type' it is very easy to design new types. For example, a counter-like type should be designed which can only be incremented. Trying to decrement an object of this type will result in a compiler error. 
```c++
using counter_t = strong_type<int, struct counter_tag, policy::increment>;

counter_t cnt{ 42 };
++cnt;          // counter_t.value == 43
// --cnt;       // is not possible
```
Due to the specific type, interfaces can be developed much more safely and clearly.
The following example illustrates this well. The interface uses POD data types as function arguments.
When the function is called, the order of the arguments cannot be guaranteed and errors can occur during execution. 
```c++
void set_window_dimension(int width, int height);
// ...
int input_width{ 800 };
int input_height{ 800 };

// interface call
void set_window_dimension(input_width, input_height);
// work's as well
void set_window_dimension(input_height, input_width);
```
A strong_type function argument, however, forces the caller side to explicitly specify the type. Among other things, this also improves the readability of the code. 
```c++
using width_t = strong_type<int, struct width_tag>;
using height_t = strong_type<int, struct height_tag>;

void set_window_dimension(width_t{ 800 }, height_t{ 600 });
```
Furthermore, the behavior and the interface of the strong_type can be extended and tested very easily. The following example shows a type that represents an alphabet. Incrementing above the last letter can throw an error or provide a new value with an index. 

```c++
template <typename T>
// A(0) ... Z(0) ... A1 ... Z1 ... A2 ... Z2 ... 
struct increment_alphabet
{
   T& operator ++ () noexcept
   {
      using type_t = typename T::underlying_t;
      static_assert(std::is_same_v<type_t, std::string>);

      // get reference to the underlaying type
      auto& result = static_cast<type_t&>(static_cast<T&>(*this));

      // modify value
      if (result[0] == 'Z') {
         const auto tmp = type_t{ next(begin(result)), end(result) };
         unsigned long long number{0};
         std::from_chars(tmp.data(), tmp.data() + tmp.size(), number);
         result = fmt::format("A{}", ++number);
      }
      else
         ++result[0];

      return static_cast<T&>(*this);
   }
};

using alhpabet_t = strong_type<
   std::string, 
   struct alhpabet_tag, 
   increment_alphabet, 
   policy::compare>;

alhpabet_t obj{ "Z" };
++obj;
REQUIRE(obj == "A1");
```

--------------
## transform<span id="transform"></span>

*#include [<sec21/transform.h>](https://github.com/MichaelMiller-/sec21/blob/master/include/sec21/transform.h)*

Transforms any given std::tuple<Ts...>.

```c++
auto input = std::make_tuple(1, 2, 3, 4.44);
auto result = transform(input, [](auto v) { return v * 2; });
   
// result is std::tuple<int, int, int, double>{ 2, 4, 6, 8.88 }; 
```


--------------
## transform_if<span id="transform_if"></span>

*#include [<sec21/transform_if.h>](https://github.com/MichaelMiller-/sec21/blob/master/include/sec21/transform_if.h)*

Transforms any element in a range, defined by [first, last), into a destination range if the predicate is satisfied. 

### Example
```c++
std::vector in{1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
std::vector<Data> result{};

transform_if(
  std::begin(in),
  std::end(in),
  std::back_inserter(result),
  [](auto i) { return i < 5; },
  [](auto i) { return Data{i}; });

// result == { Data{1}, Data{2}, Data{3}, Data{4} }; 
```

--------------
## validate<span id="validate"></span>

*#include [<sec21/validate.h>](https://github.com/MichaelMiller-/sec21/blob/master/include/sec21/validate.h)*

### Every input has to be validated

Usually if it comes to input processing we tend to write something like that:
```c++
std::string any_input_string{"..."};

if (any_input_string == "list_files")
{
  call_list_files();
}
if (any_input_string.starts_with("input_file"))
{
  auto parts = split(any_input_string, "=");
  if (parts.size() == 2 && parts[0] == "input_file" && !parts[1].empty()) {
    process_input_file(parts[1]);
  }
  throw std::invalid_argument("cannot parse 'input_file' argument");
}
// ...
else {
  throw std::invalid_argument("invalid input");
}
```
This code is really tedious and very error prune and worst of all it is not very good testable. This is where **sec21::validate** comes in place.

It's [separate concerns](https://en.wikipedia.org/wiki/Separation_of_concerns) via small pieces of code that are not tied together, that makes it by default easy extensible. This design also makes it very to test, like the following example will show. 

### Testable

```c++
// define a action
struct action1 {};

// specialize the 'validate' template class
template <>
struct validate<action1>
{
   std::optional<action1> operator()(std::string_view input) const noexcept
   {
      if (input == "action1") {
         return action1{};
      }
      return std::nullopt;
   }
};

// write some test. in this case via Catch2
TEST_CASE("validate action1")
{
  SECTION("matches with input string")
  {
    validate<action1> obj;
    REQUIRE(obj("action1").has_value());
  }
  SECTION("misspelling 1")
  {
    validate<action1> obj;
    REQUIRE(obj("action21").has_value() == false);
  }
  SECTION("misspelling 2")
  {
    validate<action1> obj;
    REQUIRE(obj("action11").has_value() == false);
  }
}
```

### Example
```c++
// user actions
struct list_files {};
struct input_file { std::filesystem::path filename{}; };

// specialize the 'validate' template class
template <>
struct sec21::validate<list_files>
{
  std::optional<list_files> operator()(std::string_view input) const noexcept
  {
    if (input == "list_files") {
      return list_files{};
    }
    return std::nullopt;
  }
};

template <>
struct sec21::validate<input_file>
{
  std::optional<input_file> operator()(std::string_view input) const
  {
    std::vector<std::string> parts{};
    boost::split(parts, input, [](auto c) { return c == '='; });

    if (size(parts) == 2 && parts[0] == "input_file" && std::filesystem::exists(parts[1])) {
      return input_file{ parts[1] };
    }
    return std::nullopt;
  }
};

// validate any input. could be commandline-arguments, file-content, console, ...
auto result = input_dispatcher<list_files, input_file>{}(any_string);

// note: 'overloaded' class is found here: https://en.cppreference.com/w/cpp/utility/variant/visit
std::visit(overloaded{
        [](list_files){ std::cout << "list files action" << std::endl; },
        [](input_file const& obj){ std::cout << "input file= " << obj.filename << std::endl; },
        [](invalid_input){ std::cout << "invalid input" << std::endl; }
    }, result);
```

Be aware that std::variant is a type-safe union and the that any missing overload results into a compile time error. Therefore it is very hard to get things wrong.


--------------
## zip<span id="zip"></span>

*#include [<sec21/zip.h>](https://github.com/MichaelMiller-/sec21/blob/master/include/sec21/zip.h)*

Iterate over several containers at the same time and call a function with the respective contents per iteration step.

### Example
```c++
std::vector keys{ 1, 2, 3 };
std::vector<std::string> values{ "foo", "bar", "baz" };
std::map<int, std::string> result;

zip(
   [&result](auto key, auto value) { result[key] = value; },
   begin(keys),
   end(keys),
   begin(values));

// result = { { 1, "foo" }, { 2, "bar" }, { 3, "baz" } }
```
Or reorder the content from a container and store it in a new one.

### Example
```c++
std::vector in{1,3,5,7,2,4,6,8};
std::vector<int> result{};

auto it1 = begin(in);
auto it2 = next(begin(in), 4);

zip([&result](auto v1, auto v2){
    result.push_back(v1);
    result.push_back(v2);
}, it1, it2, it2);

// result == { 1, 2, 3, 4, 5, 7, 8 };
```
