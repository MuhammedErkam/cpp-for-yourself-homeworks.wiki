```
Author: MuhammedErkam
Branch: homework4
Commit: ea08dc26878e38728572b90eb61ceda9a903b053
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
|  |  | Trim string | ❌ |

# Encountered errors

<details><summary><b>Homework 4 | Strings processing binaries | Trim string</b></summary>


**`Status code`** 13

**`Input`**
```
echo "  hello world   " | ./build/examples/trim_strings
```

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -1,3 +1,3 @@

 Example program that trims strings.
-Please enter a string: 
-Your trim string:'hello world'
+Please enter a string:
+Your trimmed string: 'hello world'

```

**`stdout`**
```
Example program that trims strings.
Please enter a string: 
Your trim string:'hello world'

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
