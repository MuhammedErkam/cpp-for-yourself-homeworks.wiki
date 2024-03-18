```
Author: MuhammedErkam
Branch: homework5
Commit: 0e2c3dfffb1c824bb098e1776b1700b793b3a3c5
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
 1/12 Test  #1: Image_test.test1 .................   Passed    0.00 sec
      Start  3: Image_test.test3
 2/12 Test  #2: Image_test.test2 .................   Passed    0.00 sec
      Start  4: Image_test.test4
 3/12 Test  #3: Image_test.test3 .................   Passed    0.00 sec
      Start  5: Image_test.test5
 4/12 Test  #4: Image_test.test4 .................   Passed    0.00 sec
      Start  6: Image_test.test6
 5/12 Test  #5: Image_test.test5 .................   Passed    0.00 sec
      Start  7: StbImage_test.test1
 6/12 Test  #6: Image_test.test6 .................   Passed    0.00 sec
      Start  8: StbImage_test.test2
 7/12 Test  #7: StbImage_test.test1 ..............   Passed    0.00 sec
      Start  9: StbImage_test.test3
 8/12 Test  #8: StbImage_test.test2 ..............   Passed    0.00 sec
      Start 10: StbImage_test.test4
 9/12 Test  #9: StbImage_test.test3 ..............   Passed    0.00 sec
      Start 11: PixelateImage.test1
10/12 Test #10: StbImage_test.test4 ..............   Passed    0.00 sec
      Start 12: Drawer_Test.test1
11/12 Test #12: Drawer_Test.test1 ................***Failed    0.00 sec
Running main() from /tmp/homework_checker/pixelator_1cd5488e16ae206dbbbecfde829292b3/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = Drawer_Test.test1
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from Drawer_Test
[ RUN      ] Drawer_Test.test1
/tmp/homework_checker/pixelator_1cd5488e16ae206dbbbecfde829292b3/pixelator/drawer_test.cpp:25: Failure
Expected equality of these values:
  str
    Which is: "\x1B[39m\x1B[48;2;0;0;0m   \x1B[39m\x1B[49m   \r\n\x1B[39m\x1B[48;2;0;0;0m   \x1B[39m\x1B[49m   \r\n\x1B[39m\x1B[48;2;255;255;255m   \x1B[39m\x1B[49m   "
  drawer.ToString()
    Which is: "\x1B[39m\x1B[40m   \x1B[39m\x1B[49m   \r\n\x1B[39m\x1B[40m   \x1B[39m\x1B[49m   \r\n\x1B[39m\x1B[107m   \x1B[39m\x1B[49m   "
With diff:
@@ -1,3 +1,3 @@
-\x1B[39m\x1B[48;2;0;0;0m   \x1B[39m\x1B[49m   \r
-\x1B[39m\x1B[48;2;0;0;0m   \x1B[39m\x1B[49m   \r
-\x1B[39m\x1B[48;2;255;255;255m   \x1B[39m\x1B[49m   
+\x1B[39m\x1B[40m   \x1B[39m\x1B[49m   \r
+\x1B[39m\x1B[40m   \x1B[39m\x1B[49m   \r
+\x1B[39m\x1B[107m   \x1B[39m\x1B[49m   


[  FAILED  ] Drawer_Test.test1 (0 ms)
[----------] 1 test from Drawer_Test (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] Drawer_Test.test1

 1 FAILED TEST

12/12 Test #11: PixelateImage.test1 ..............   Passed    0.01 sec

92% tests passed, 1 tests failed out of 12

Total Test time (real) =   0.02 sec

The following tests FAILED:
	 12 - Drawer_Test.test1 (Failed)

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
