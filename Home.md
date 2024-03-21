```
Author: MuhammedErkam
Branch: homework5
Commit: f0fa391c684dbf65c56098b06eff4c5d0c267019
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
|  |  | Inject and build validation tests | ✅ |
|  |  | Run your and validation tests | ❌ |

# Encountered errors

<details><summary><b>Homework 5 | Pixelator build | Run your and validation tests</b></summary>


**`Status code`** 8

**`stderr`**
```css
Errors while running CTest

```

**`stdout`**
```
Internal ctest changing into directory: /tmp/homework_checker/pixelator_1cd5488e16ae206dbbbecfde829292b3/build
Test project /tmp/homework_checker/pixelator_1cd5488e16ae206dbbbecfde829292b3/build
      Start 11: PixelateImage.test1
      Start  2: Image_test.test2
 1/23 Test  #2: Image_test.test2 .................................................   Passed    0.00 sec
      Start  9: StbImage_test.test3
 2/23 Test  #9: StbImage_test.test3 ..............................................   Passed    0.00 sec
      Start 10: StbImage_test.test4
 3/23 Test #10: StbImage_test.test4 ..............................................   Passed    0.00 sec
      Start  6: Image_test.test6
 4/23 Test #11: PixelateImage.test1 ..............................................   Passed    0.01 sec
      Start  8: StbImage_test.test2
 5/23 Test  #6: Image_test.test6 .................................................   Passed    0.00 sec
      Start  4: Image_test.test4
 6/23 Test  #8: StbImage_test.test2 ..............................................   Passed    0.00 sec
      Start  7: StbImage_test.test1
 7/23 Test  #4: Image_test.test4 .................................................   Passed    0.00 sec
      Start  5: Image_test.test5
 8/23 Test  #7: StbImage_test.test1 ..............................................   Passed    0.00 sec
      Start 12: Drawer_Test.test1
 9/23 Test  #5: Image_test.test5 .................................................   Passed    0.00 sec
      Start  1: Image_test.test1
10/23 Test #12: Drawer_Test.test1 ................................................   Passed    0.00 sec
      Start  3: Image_test.test3
11/23 Test  #1: Image_test.test1 .................................................   Passed    0.00 sec
      Start 13: DrawerValidationTest.InitializeWithFixedSize
12/23 Test  #3: Image_test.test3 .................................................   Passed    0.00 sec
      Start 14: DrawerValidationTest.SetFromImage
13/23 Test #13: DrawerValidationTest.InitializeWithFixedSize .....................***Failed    0.00 sec
Running main() from /tmp/homework_checker/pixelator_1cd5488e16ae206dbbbecfde829292b3/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = DrawerValidationTest.InitializeWithFixedSize
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from DrawerValidationTest
[ RUN      ] DrawerValidationTest.InitializeWithFixedSize
/tmp/homework_checker/pixelator_1cd5488e16ae206dbbbecfde829292b3/validation_tests/drawer_test.cpp:16: Failure
Expected equality of these values:
  drawer.size().cols
    Which is: 42
  84

/tmp/homework_checker/pixelator_1cd5488e16ae206dbbbecfde829292b3/validation_tests/drawer_test.cpp:18: Failure
Expected equality of these values:
  drawer.cols()
    Which is: 42
  84

[  FAILED  ] DrawerValidationTest.InitializeWithFixedSize (0 ms)
[----------] 1 test from DrawerValidationTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] DrawerValidationTest.InitializeWithFixedSize

 1 FAILED TEST

      Start 15: ImageValidationTest.DefaultConstructorCreatesAnEmptyImage
14/23 Test #14: DrawerValidationTest.SetFromImage ................................   Passed    0.00 sec
      Start 16: ImageValidationTest.ImageCreatedWithSizeHasCorrectSize
15/23 Test #15: ImageValidationTest.DefaultConstructorCreatesAnEmptyImage ........   Passed    0.00 sec
      Start 17: ImageValidationTest.ImageCreatedWithSizeHasCorrectDefaultColor
16/23 Test #16: ImageValidationTest.ImageCreatedWithSizeHasCorrectSize ...........   Passed    0.00 sec
      Start 18: ImageTest.AtMethodSetsAndReturnsCorrectColor
17/23 Test #17: ImageValidationTest.ImageCreatedWithSizeHasCorrectDefaultColor ...   Passed    0.00 sec
      Start 19: ImageTest.CanBeConstructedByCopyingAnExistingImage
18/23 Test #18: ImageTest.AtMethodSetsAndReturnsCorrectColor .....................   Passed    0.00 sec
      Start 20: ImageTest.CanBeConstructedByMovingAnExistingImage
19/23 Test #19: ImageTest.CanBeConstructedByCopyingAnExistingImage ...............   Passed    0.00 sec
      Start 21: StbImageDataViewValidationTest.Initialization
20/23 Test #20: ImageTest.CanBeConstructedByMovingAnExistingImage ................   Passed    0.00 sec
      Start 22: StbImageDataViewValidationTest.MoveConstructor
21/23 Test #21: StbImageDataViewValidationTest.Initialization ....................   Passed    0.00 sec
      Start 23: StbImageDataViewValidationTest.MoveAssignmentOperator
22/23 Test #22: StbImageDataViewValidationTest.MoveConstructor ...................   Passed    0.00 sec
23/23 Test #23: StbImageDataViewValidationTest.MoveAssignmentOperator ............   Passed    0.00 sec

96% tests passed, 1 tests failed out of 23

Total Test time (real) =   0.03 sec

The following tests FAILED:
	 13 - DrawerValidationTest.InitializeWithFixedSize (Failed)

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
