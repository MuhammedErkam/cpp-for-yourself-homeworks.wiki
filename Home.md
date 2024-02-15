```
Author: MuhammedErkam
Branch: homework4
Commit: 1455f0b3ef22de461d8421b0c22631cd84f5fbe9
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
|  |  | Build code | ❌ |
|  | Strings processing binaries | Configure CMake | ✅ |
|  |  | Build code | ❌ |

# Encountered errors

<details><summary><b>Homework 4 | Strings processing library | Build code</b></summary>


**`Status code`** 2

**`stderr`**
```css
c++: fatal error: cannot specify ‘-o’ with ‘-c’, ‘-S’ or ‘-E’ with multiple files
compilation terminated.
c++: fatal error: cannot specify ‘-o’ with ‘-c’, ‘-S’ or ‘-E’ with multiple files
compilation terminated.
gmake[2]: *** [no_strings_attached/CMakeFiles/string_split.dir/build.make:76: no_strings_attached/CMakeFiles/string_split.dir/string_split.cpp.o] Error 1
gmake[2]: *** [no_strings_attached/CMakeFiles/string_trim.dir/build.make:76: no_strings_attached/CMakeFiles/string_trim.dir/string_trim.cpp.o] Error 1
gmake[1]: *** [CMakeFiles/Makefile2:949: no_strings_attached/CMakeFiles/string_split.dir/all] Error 2
gmake[1]: *** Waiting for unfinished jobs....
gmake[1]: *** [CMakeFiles/Makefile2:975: no_strings_attached/CMakeFiles/string_trim.dir/all] Error 2
gmake: *** [Makefile:146: all] Error 2

```

**`stdout`**
```
[  5%] Building CXX object no_strings_attached/CMakeFiles/string_split.dir/string_split.cpp.o
[ 10%] Building CXX object no_strings_attached/CMakeFiles/string_trim.dir/string_trim.cpp.o

```


--------

</details>


<details><summary><b>Homework 4 | Strings processing binaries | Build code</b></summary>


**`Status code`** 2

**`stderr`**
```css
c++: fatal error: cannot specify ‘-o’ with ‘-c’, ‘-S’ or ‘-E’ with multiple files
compilation terminated.
c++: fatal error: cannot specify ‘-o’ with ‘-c’, ‘-S’ or ‘-E’ with multiple files
compilation terminated.
gmake[2]: *** [no_strings_attached/CMakeFiles/string_split.dir/build.make:76: no_strings_attached/CMakeFiles/string_split.dir/string_split.cpp.o] Error 1
gmake[1]: *** [CMakeFiles/Makefile2:949: no_strings_attached/CMakeFiles/string_split.dir/all] Error 2
gmake[1]: *** Waiting for unfinished jobs....
gmake[2]: *** [no_strings_attached/CMakeFiles/string_trim.dir/build.make:76: no_strings_attached/CMakeFiles/string_trim.dir/string_trim.cpp.o] Error 1
gmake[1]: *** [CMakeFiles/Makefile2:975: no_strings_attached/CMakeFiles/string_trim.dir/all] Error 2
gmake: *** [Makefile:146: all] Error 2

```

**`stdout`**
```
[  5%] Building CXX object no_strings_attached/CMakeFiles/string_split.dir/string_split.cpp.o
[ 10%] Building CXX object no_strings_attached/CMakeFiles/string_trim.dir/string_trim.cpp.o

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
