```
Author: MuhammedErkam
Branch: homework5
Commit: 7e7d356bc8f09f4938bd188eba7570074c1524f3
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
|  |  | Run your tests | ❌ |

# Encountered errors

<details><summary><b>Homework 5 | Pixelator build | Run your tests</b></summary>


**`Status code`** 8

**`stderr`**
```css
Errors while running CTest

```

**`stdout`**
```
Internal ctest changing into directory: /tmp/homework_checker/pixelator_1cd5488e16ae206dbbbecfde829292b3/build
Test project /tmp/homework_checker/pixelator_1cd5488e16ae206dbbbecfde829292b3/build
      Start  1: Image_test.test1
      Start  2: Image_test.test2
 1/11 Test  #1: Image_test.test1 .................   Passed    0.00 sec
      Start  3: Image_test.test3
 2/11 Test  #2: Image_test.test2 .................   Passed    0.00 sec
      Start  4: Image_test.test4
 3/11 Test  #3: Image_test.test3 .................   Passed    0.00 sec
      Start  5: Image_test.test5
 4/11 Test  #4: Image_test.test4 .................   Passed    0.00 sec
      Start  6: Image_test.test6
 5/11 Test  #5: Image_test.test5 .................   Passed    0.00 sec
      Start  7: StbImage_test.test1
 6/11 Test  #6: Image_test.test6 .................   Passed    0.00 sec
      Start  8: StbImage_test.test2
 7/11 Test  #7: StbImage_test.test1 ..............   Passed    0.00 sec
      Start  9: StbImage_test.test3
 8/11 Test  #8: StbImage_test.test2 ..............***Failed    0.00 sec
Running main() from /tmp/homework_checker/pixelator_1cd5488e16ae206dbbbecfde829292b3/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = StbImage_test.test2
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from StbImage_test
[ RUN      ] StbImage_test.test2
Failed to load image data from file: "/home/erkam/Desktop/Projects/CppCourse/cpp-for-yourself-homeworks/homeworks/homework_5/pixelator/pixelator/test_data/test.png"
/tmp/homework_checker/pixelator_1cd5488e16ae206dbbbecfde829292b3/pixelator/stb_image_data_view_test.cpp:30: Failure
Expected equality of these values:
  empty
    Which is: false
  image.empty()
    Which is: true

/tmp/homework_checker/pixelator_1cd5488e16ae206dbbbecfde829292b3/pixelator/stb_image_data_view_test.cpp:31: Failure
Expected equality of these values:
  row
    Which is: 6
  image.rows()
    Which is: 0

/tmp/homework_checker/pixelator_1cd5488e16ae206dbbbecfde829292b3/pixelator/stb_image_data_view_test.cpp:32: Failure
Expected equality of these values:
  col
    Which is: 4
  image.cols()
    Which is: 0

/tmp/homework_checker/pixelator_1cd5488e16ae206dbbbecfde829292b3/pixelator/stb_image_data_view_test.cpp:33: Failure
Expected equality of these values:
  s.row
    Which is: 6
  image.size().row
    Which is: 0

/tmp/homework_checker/pixelator_1cd5488e16ae206dbbbecfde829292b3/pixelator/stb_image_data_view_test.cpp:34: Failure
Expected equality of these values:
  s.col
    Which is: 4
  image.size().col
    Which is: 0

[  FAILED  ] StbImage_test.test2 (0 ms)
[----------] 1 test from StbImage_test (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] StbImage_test.test2

 1 FAILED TEST

      Start 10: StbImage_test.test4
 9/11 Test #10: StbImage_test.test4 ..............***Exception: SegFault  0.09 sec
Running main() from /tmp/homework_checker/pixelator_1cd5488e16ae206dbbbecfde829292b3/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = StbImage_test.test4
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from StbImage_test
[ RUN      ] StbImage_test.test4
Failed to load image data from file: "/home/erkam/Desktop/Projects/CppCourse/cpp-for-yourself-homeworks/homeworks/homework_5/pixelator/pixelator/test_data/test.png"

      Start 11: PixelateImage.test1
10/11 Test #11: PixelateImage.test1 ..............***Failed    0.00 sec
Running main() from /tmp/homework_checker/pixelator_1cd5488e16ae206dbbbecfde829292b3/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = PixelateImage.test1
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from PixelateImage
[ RUN      ] PixelateImage.test1
Failed to load image data from file: "/home/erkam/Desktop/Projects/CppCourse/cpp-for-yourself-homeworks/homeworks/homework_5/pixelator/pixelator/test_data/grumpy_little.png"
unknown file: Failure
C++ exception with description "cannot create std::vector larger than max_size()" thrown in the test body.

[  FAILED  ] PixelateImage.test1 (0 ms)
[----------] 1 test from PixelateImage (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] PixelateImage.test1

 1 FAILED TEST

11/11 Test  #9: StbImage_test.test3 ..............***Exception: SegFault  0.10 sec
Running main() from /tmp/homework_checker/pixelator_1cd5488e16ae206dbbbecfde829292b3/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = StbImage_test.test3
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from StbImage_test
[ RUN      ] StbImage_test.test3
Failed to load image data from file: "/home/erkam/Desktop/Projects/CppCourse/cpp-for-yourself-homeworks/homeworks/homework_5/pixelator/pixelator/test_data/test.png"


64% tests passed, 4 tests failed out of 11

Total Test time (real) =   0.11 sec

The following tests FAILED:
	  8 - StbImage_test.test2 (Failed)
	  9 - StbImage_test.test3 (SEGFAULT)
	 10 - StbImage_test.test4 (SEGFAULT)
	 11 - PixelateImage.test1 (Failed)

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
