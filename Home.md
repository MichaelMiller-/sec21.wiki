**sec21** is a collection of useful functions and classes and the boilerplate for a lot of my projects.

## Resources
- [Usage](#usage)
- API-Reference
   - [all_of / any_of](https://github.com/MichaelMiller-/sec21/wiki/all_of-any_of)
   - [arity](https://github.com/MichaelMiller-/sec21/wiki/arity)
   - [array_qvm_vec_traits](https://github.com/MichaelMiller-/sec21/wiki/array_qvm_vec_traits)
   - [bit_pattern](https://github.com/MichaelMiller-/sec21/wiki/bit_pattern)
   - [blob](https://github.com/MichaelMiller-/sec21/wiki/blob)
   - [concat](https://github.com/MichaelMiller-/sec21/wiki/concat)
   - [expects](https://github.com/MichaelMiller-/sec21/wiki/expects)
   - [fixed_string](https://github.com/MichaelMiller-/sec21/wiki/fixed_string)
   - [for_each_adjacent](https://github.com/MichaelMiller-/sec21/wiki/for_each_adjacent)
   - [for_each_chunk](https://github.com/MichaelMiller-/sec21/wiki/for_each_chunk)
   - [for_each_indexed](https://github.com/MichaelMiller-/sec21/wiki/for_each_indexed)
   - [json_serializer](https://github.com/MichaelMiller-/sec21/wiki/json_serializer)
   - [limited_quantity](https://github.com/MichaelMiller-/sec21/wiki/limited_quantity)
   - [memory](https://github.com/MichaelMiller-/sec21/wiki/memory)
   - [overloaded](https://github.com/MichaelMiller-/sec21/wiki/overloaded)
   - [scope_guard](https://github.com/MichaelMiller-/sec21/wiki/scope_guard)
   - [split_if](https://github.com/MichaelMiller-/sec21/wiki/split_if)
   - [strong_type](https://github.com/MichaelMiller-/sec21/wiki/strong_type)
   - [to_array](https://github.com/MichaelMiller-/sec21/wiki/to_array)
   - [transform_if](https://github.com/MichaelMiller-/sec21/wiki/transform_if)
   - [transform](https://github.com/MichaelMiller-/sec21/wiki/transform)
   - [validate](https://github.com/MichaelMiller-/sec21/wiki/validate)
   - [zip](https://github.com/MichaelMiller-/sec21/wiki/zip)
- [Type traits](https://github.com/MichaelMiller-/sec21/wiki/Type-traits)
   - [contains](https://github.com/MichaelMiller-/sec21/wiki/type_traits.contains)
   - [index_of](https://github.com/MichaelMiller-/sec21/wiki/type_traits.index_of)
   - [instance_of](https://github.com/MichaelMiller-/sec21/wiki/type_traits.instance_of)
   - [is_specialized](https://github.com/MichaelMiller-/sec21/wiki/type_traits.is_specialized) 
   - [is_std_string](https://github.com/MichaelMiller-/sec21/wiki/type_traits.is_std_string)
   - [is_tuple](https://github.com/MichaelMiller-/sec21/wiki/type_traits.is_tuple)
   - [member_pointer_traits](https://github.com/MichaelMiller-/sec21/wiki/type_traits.member_pointer_traits)
- [Reflection](https://github.com/MichaelMiller-/sec21/wiki/Reflection)
   - [SQL database support](https://github.com/MichaelMiller-/sec21/wiki/SQL-database-support)
   - [CSV writer](https://github.com/MichaelMiller-/sec21/wiki/CSV-writer)
- [Units](https://github.com/MichaelMiller-/sec21/wiki/Units)


# Usage
## Build and install using CMake
Building with CMake on Linux is very easy, just use the following shell commands:
```sh
git clone https://github.com/MichaelMiller-/sec21
cd sec21
mkdir _build && cd _build/
cmake ..
sudo make install
```

## Usage in CMake projects
If you have installed **sec21** system-wide you can use the CMake-package-system.
```cmake
find_package(sec21 CONFIG REQUIRED)
## ...
target_link_libraries(${PROJECT_NAME} PRIVATE sec21::sec21)
```

## Using FetchContent

Alternatively, the project can also be used only in a private context. Simply add the following to your CMakeLists.txt:
```cmake
## If BUILD_TESTING for sec21 is enabled make sure that Catch2 is available.
## find_package(Catch2 CONFIG REQUIRED)

include(FetchContent)
FetchContent_Declare(sec21
        GIT_REPOSITORY https://github.com/MichaelMiller-/sec21
        GIT_TAG ... # Commit hash
        )
FetchContent_MakeAvailable(sec21)
set_target_properties(sec21 PROPERTIES BUILD_TESTING FALSE)

## Link against sec21::sec21
target_link_libraries(${PROJECT_NAME} PRIVATE sec21::sec21)
```
