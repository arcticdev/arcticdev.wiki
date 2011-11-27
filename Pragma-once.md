* In the **C** and **C++** programming languages, **#pragma once** is a non-standard but widely supported preprocessor directive designed to cause the current source file to be included only once in a single compilation.*  Thus, **#pragma once** serves the same purpose as **#include guards**, but with several advantages, including: less code, avoiding name clashes, and sometimes improved compile speed.
# Advantages and disadvantages
* Using **#pragma once** instead of include guards will typically increase compilation speed since it is a higher-level mechanism; the compiler itself can compare filenames or inodes without having to invoke the C preprocessor to scan the header for **#ifndef** and **#endif**.
* Some compilers such as GCC, Clang, and EDG-based compilers include special speedup code to recognize and optimize the handling of include guards, and thus little or no speedup benefit is obtained from the use of **#pragma once**.
* However, this high-level handling is not perfect; the programmer must rely on the compiler to handle **#pragma once** correctly. If the compiler makes a mistake, for example by failing to recognize that two symbolic links with different names point to the same file, then the compilation will fail. * Compilers with #pragma once-related bugs included LCC-Win32 as of 2004 and GCC as of 1998.
* GCC originally gave a warning declaring **#pragma once** "obsolete" when compiling code that used it. However, with the 3.4 release of GCC, the #pragma once handling code was fixed to behave correctly with symbolic and hard links. The feature was "un-deprecated" and the warning removed.
*  Both **#pragma once** and include guards can be used to write portable code that can also take advantage of 
*  **#pragma once** optimizations the compiler may support

1. ^ http://gcc.gnu.org/onlinedocs/gcc-2.95.3/cpp_1.html#SEC8
2. ^ http://clang.llvm.org/docs/InternalsManual.html#MultipleIncludeOpt
3. ^ http://groups.google.com/groups?selm=bvjqhn$q5o@news-reader1.wanadoo.fr
4. ^ http://groups.google.com/groups?selm=488cbfe1.0304061213.264d94d@posting.google.com
5. ^ http://gcc.gnu.org/onlinedocs/gcc-2.95.3/cpp_1.html#SEC8
6. ^ http://gcc.gnu.org/onlinedocs/gcc-4.0.3/cpp/Obsolete-once_002donly-headers.html#Obsolete-once_002donly-headers
7. ^ http://gcc.gnu.org/gcc-3.4/changes.html
8. ^ http://www.comeaucomputing.com/4.0/docs/userman/pragma.html
9. ^ http://www.digitalmars.com/ctg/pragmas.html#once
10. ^ http://gcc.gnu.org/onlinedocs/gcc-4.6.2/cpp/Alternatives-to-Wrapper-_0023ifndef.html
11. ^ http://secure-software.intel.com/en-us/articles/cdiag1782/#comment-9466
12. ^ http://msdn.microsoft.com/en-us/library/4141z1cx.aspx

