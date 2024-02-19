```
Author: MuhammedErkam
Branch: homework5
Commit: a24697573c6d0f9b2bf44c9bcb48d9e65b271d60
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ✅ |
| Homework 1 | Print hello world | Build binary | ✅ |
|  |  | Output is correct | ✅ |
| Homework 2 | Fortune teller | Build binary | ✅ |
|  |  | Fortune telling checks out for you in spring | ✅ |
|  |  | Fortune telling checks out for me in autumn | ✅ |
| Homework 3 | Guessing game | Build binary | ✅ |
|  |  | Guess 1 out of 1 numbers | ✅ |
|  |  | Guess after some searching | ✅ |
| Homework 4 | Strings processing library | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Run your tests | ✅ |
|  |  | Inject and build validation tests | ✅ |
|  |  | Run your and validation tests | ✅ |
|  | Strings processing binaries | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Split string | ✅ |
|  |  | Trim string | ✅ |
| Homework 5 | Pixelator build | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Run your tests | ✅ |
|  |  | Inject and build validation tests | ❌ |

# Encountered errors

<details><summary><b>Homework 5 | Pixelator build | Inject and build validation tests</b></summary>


**`Status code`** 2

**`stderr`**
```css
In file included from /tmp/homework_checker/pixelator_1cd5488e16ae206dbbbecfde829292b3/validation_tests/image_test.cpp:1:
/tmp/homework_checker/pixelator_1cd5488e16ae206dbbbecfde829292b3/pixelator/image.hpp:3:10: fatal error: ../external/ftxui/include/ftxui/screen/color.hpp: No such file or directory
    3 | #include <../external/ftxui/include/ftxui/screen/color.hpp>
      |          ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
compilation terminated.
gmake[2]: *** [validation_tests/CMakeFiles/validation_tests.dir/build.make:90: validation_tests/CMakeFiles/validation_tests.dir/image_test.cpp.o] Error 1
gmake[2]: *** Waiting for unfinished jobs....
In file included from /tmp/homework_checker/pixelator_1cd5488e16ae206dbbbecfde829292b3/pixelator/drawer.hpp:3,
                 from /tmp/homework_checker/pixelator_1cd5488e16ae206dbbbecfde829292b3/validation_tests/drawer_test.cpp:1:
/tmp/homework_checker/pixelator_1cd5488e16ae206dbbbecfde829292b3/external/ftxui/include/ftxui/screen/screen.hpp:12:10: fatal error: ftxui/screen/box.hpp: No such file or directory
   12 | #include "ftxui/screen/box.hpp"       // for Box
      |          ^~~~~~~~~~~~~~~~~~~~~~
compilation terminated.
gmake[2]: *** [validation_tests/CMakeFiles/validation_tests.dir/build.make:76: validation_tests/CMakeFiles/validation_tests.dir/drawer_test.cpp.o] Error 1
gmake[1]: *** [CMakeFiles/Makefile2:1401: validation_tests/CMakeFiles/validation_tests.dir/all] Error 2
gmake[1]: *** Waiting for unfinished jobs....
gmake: *** [Makefile:166: all] Error 2

```

**`stdout`**
```
-- CMAKE_BUILD_TYPE: Release
-- ┌─ FTXUI options ─────────────────────
-- │ FTXUI_ENABLE_INSTALL     : ON
-- │ FTXUI_BUILD_EXAMPLES     : OFF
-- │ FTXUI_QUIET              : OFF
-- │ FTXUI_BUILD_DOCS         : OFF
-- │ FTXUI_BUILD_TESTS        : OFF
-- │ FTXUI_BUILD_TESTS_FUZZER : OFF
-- │ FTXUI_ENABLE_COVERAGE    : OFF
-- │ FTXUI_DEV_WARNINGS       : OFF
-- │ FTXUI_CLANG_TIDY         : OFF
-- └─────────────────────────────────────
-- Configuring done (0.0s)
-- Generating done (0.0s)
-- Build files have been written to: /tmp/homework_checker/pixelator_1cd5488e16ae206dbbbecfde829292b3/build
[  2%] Built target gtest
[  9%] Built target screen
[ 11%] Built target use_stb_image
[ 13%] Built target gmock
[ 15%] Built target gtest_main
[ 17%] Built target use_ftxui
[ 19%] Built target pixelate
[ 20%] Building CXX object validation_tests/CMakeFiles/validation_tests.dir/drawer_test.cpp.o
[ 61%] Built target dom
[ 62%] Building CXX object validation_tests/CMakeFiles/validation_tests.dir/image_test.cpp.o
[ 64%] Built target gmock_main
[ 89%] Built target component

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
