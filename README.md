
# C++ Syntax Guide
### From Essential to Advanced and Less Common Syntax

A practical reference guide to C++ syntax, covering the fundamentals, commonly used language constructs, object-oriented programming, memory management, modern C++ features, and advanced language capabilities.

---

## Table of Contents

1. [Basic Structure](#1-basic-program-structure)
2. [Variables and Data Types](#2-variables-and-data-types)
3. [Operators](#3-operators)
4. [Input and Output](#4-input-and-output)
5. [Conditional Statements](#5-conditional-statements)
6. [Loops](#6-loops)
7. [Functions](#7-functions)
8. [Arrays and Strings](#8-arrays-and-strings)
9. [Pointers and References](#9-pointers-and-references)
10. [Structures and Enumerations](#10-structures-and-enumerations)
11. [Object-Oriented Programming](#11-object-oriented-programming)
12. [Memory Management](#12-memory-management)
13. [STL - Standard Template Library](#13-standard-template-library)
14. [Templates](#14-templates)
15. [Exception Handling](#15-exception-handling)
16. [File Handling](#16-file-handling)
17. [Lambda Expressions](#17-lambda-expressions)
18. [Modern C++ Features](#18-modern-c-features)
19. [Advanced C++ Syntax](#19-advanced-c-syntax)
20. [Preprocessor Directives](#20-preprocessor-directives)
21. [Less Common Language Features](#21-less-common-language-features)

---

# 1. Basic Program Structure

The fundamental structure of a C++ program.

```cpp
#include <iostream>

using namespace std;

int main() {
    cout << "Hello, World!" << endl;

    return 0;
}
```

### Important elements

| Syntax | Description |
|---|---|
| `#include` | Includes a library or header |
| `int main()` | Program entry point |
| `{ }` | Defines a code block |
| `;` | Terminates a statement |
| `//` | Single-line comment |
| `/* */` | Multi-line comment |
| `return` | Returns a value from a function |
| `using namespace` | Makes namespace members accessible |

### Comments

```cpp
// Single-line comment

/*
   Multi-line comment
*/
```

---

# 2. Variables and Data Types

Variables store information used by a program.

### Primitive data types

```cpp
int age = 25;
float temperature = 36.5f;
double price = 19.99;
char grade = 'A';
bool isActive = true;
```

| Type | Description |
|---|---|
| `int` | Integer |
| `float` | Single-precision floating point |
| `double` | Double-precision floating point |
| `char` | Character |
| `bool` | Boolean |
| `void` | No value |
| `auto` | Compiler-deduced type |

### Type modifiers

```cpp
short int a = 10;
long int b = 100000L;
long long int c = 1000000LL;

unsigned int d = 100;
signed int e = -100;

long double f = 3.141592L;
```

### Constants

```cpp
const int MAX_SIZE = 100;

constexpr double PI = 3.14159;
```

- `const`: Prevents modification through that variable.
- `constexpr`: Requires compile-time evaluation where applicable.

### Type inference

```cpp
auto number = 42;
auto decimal = 3.14;
auto text = "Hello";
```

### Type conversion

```cpp
int a = 10;
double b = static_cast<double>(a);

int c = static_cast<int>(3.14);
```

---

# 3. Operators

Operators perform operations on variables and values.

### Arithmetic operators

```cpp
int a = 10;
int b = 3;

a + b; // Addition
a - b; // Subtraction
a * b; // Multiplication
a / b; // Division
a % b; // Modulo
```

### Assignment operators

```cpp
a = 10;
a += 5;
a -= 5;
a *= 2;
a /= 2;
a %= 3;
```

### Comparison operators

```cpp
a == b; // Equal
a != b; // Not equal
a > b;
a < b;
a >= b;
a <= b;
```

### Logical operators

```cpp
a && b; // AND
a || b; // OR
!a;     // NOT
```

### Increment and decrement

```cpp
a++;
++a;

a--;
--a;
```

### Bitwise operators

```cpp
a & b;  // AND
a | b;  // OR
a ^ b;  // XOR
~a;     // NOT
a << 1; // Left shift
a >> 1; // Right shift
```

### Ternary operator

```cpp
int max = (a > b) ? a : b;
```

### Operator precedence

Operators have different precedence levels. Parentheses should be used to make complex expressions clearer.

```cpp
int result = (a + b) * 2;
```

---

# 4. Input and Output

The standard input/output library is one of the most frequently used C++ features.

```cpp
#include <iostream>

int main() {
    int age;

    std::cout << "Enter age: ";
    std::cin >> age;

    std::cout << "Age: " << age << '\n';

    return 0;
}
```

### Common stream operations

```cpp
std::cout << "Output";
std::cin >> variable;
std::cerr << "Error";
std::clog << "Log";
```

### Reading complete lines

```cpp
#include <string>
#include <iostream>

std::string name;

std::getline(std::cin, name);
```

### Formatting output

```cpp
#include <iomanip>

double value = 12.34567;

std::cout << std::fixed
          << std::setprecision(2)
          << value;
```

---

# 5. Conditional Statements

Used to execute code depending on conditions.

### if / else

```cpp
if (age >= 18) {
    std::cout << "Adult";
}
else if (age >= 13) {
    std::cout << "Teenager";
}
else {
    std::cout << "Child";
}
```

### switch

```cpp
switch (option) {
    case 1:
        std::cout << "Option 1";
        break;

    case 2:
        std::cout << "Option 2";
        break;

    default:
        std::cout << "Unknown";
        break;
}
```

### Ternary conditional

```cpp
std::string result = (age >= 18) ? "Adult" : "Minor";
```

### Modern switch expressions (C++17)

C++ does not have a dedicated switch expression, but `if` initialization and other constructs can improve conditional code.

---

# 6. Loops

Loops repeat instructions.

### for loop

```cpp
for (int i = 0; i < 10; i++) {
    std::cout << i << '\n';
}
```

### while loop

```cpp
int i = 0;

while (i < 10) {
    std::cout << i << '\n';
    i++;
}
```

### do-while loop

```cpp
int i = 0;

do {
    std::cout << i << '\n';
    i++;
} while (i < 10);
```

### Range-based for loop (C++11)

```cpp
int numbers[] = {1, 2, 3, 4};

for (int number : numbers) {
    std::cout << number << '\n';
}
```

### Loop control

```cpp
break;     // Exit loop
continue;  // Skip current iteration
```

---

# 7. Functions

Functions organize reusable blocks of code.

### Function declaration and definition

```cpp
int add(int a, int b);

int add(int a, int b) {
    return a + b;
}
```

### Calling a function

```cpp
int result = add(5, 3);
```

### Default parameters

```cpp
void greet(std::string name = "Guest") {
    std::cout << "Hello " << name;
}
```

### Pass by value

```cpp
void modify(int value) {
    value = 100;
}
```

### Pass by reference

```cpp
void modify(int& value) {
    value = 100;
}
```

### Pass by constant reference

```cpp
void print(const std::string& text) {
    std::cout << text;
}
```

### Function overloading

```cpp
int sum(int a, int b) {
    return a + b;
}

double sum(double a, double b) {
    return a + b;
}
```

### Inline functions

```cpp
inline int square(int x) {
    return x * x;
}
```

### Recursive functions

```cpp
int factorial(int n) {
    if (n <= 1)
        return 1;

    return n * factorial(n - 1);
}
```

---

# 8. Arrays and Strings

### Static arrays

```cpp
int numbers[5] = {1, 2, 3, 4, 5};

std::cout << numbers[0];
```

### Multidimensional arrays

```cpp
int matrix[2][2] = {
    {1, 2},
    {3, 4}
};
```

### C-style strings

```cpp
char name[] = "John";
```

### std::string

```cpp
#include <string>

std::string text = "Hello";

text.length();
text.size();
text.empty();
text.append(" World");
text.substr(0, 3);
text.find("lo");
text.replace(0, 5, "Hi");
```

### std::array (C++11)

```cpp
#include <array>

std::array<int, 3> numbers = {1, 2, 3};
```

### std::vector

```cpp
#include <vector>

std::vector<int> numbers = {1, 2, 3};

numbers.push_back(4);
numbers.pop_back();
numbers.size();
numbers.clear();
numbers.at(0);
```

---

# 9. Pointers and References

Pointers store memory addresses. References provide aliases for existing variables.

### Pointers

```cpp
int number = 10;

int* ptr = &number;

std::cout << *ptr;
```

| Operator | Meaning |
|---|---|
| `&` | Address-of |
| `*` | Dereference |
| `nullptr` | Null pointer |

### Pointer modification

```cpp
int number = 10;
int* ptr = &number;

*ptr = 20;
```

### References

```cpp
int number = 10;

int& ref = number;

ref = 20;
```

### Constant pointers

```cpp
const int* ptr1;       // Pointer to const int
int* const ptr2 = nullptr; // Const pointer
const int* const ptr3 = nullptr;
```

### Pointer arithmetic

```cpp
int numbers[] = {10, 20, 30};

int* ptr = numbers;

ptr++;
```

### Double pointers

```cpp
int number = 10;

int* ptr = &number;
int** ptr2 = &ptr;
```

---

# 10. Structures and Enumerations

### Structures

```cpp
struct Person {
    std::string name;
    int age;
};

Person person = {"John", 25};
```

### Enumerations

```cpp
enum Direction {
    NORTH,
    SOUTH,
    EAST,
    WEST
};

Direction direction = NORTH;
```

### Scoped enumerations (C++11)

```cpp
enum class Status {
    SUCCESS,
    ERROR,
    PENDING
};

Status status = Status::SUCCESS;
```

### Type aliases

```cpp
using Integer = int;

typedef unsigned int uint;
```

---

# 11. Object-Oriented Programming

C++ supports object-oriented programming through classes and objects.

### Classes and objects

```cpp
class Person {
public:
    std::string name;
    int age;

    void greet() {
        std::cout << "Hello!";
    }
};

Person person;

person.name = "John";
person.age = 25;
person.greet();
```

### Access modifiers

```cpp
class Example {
public:
    int a;

protected:
    int b;

private:
    int c;
};
```

| Modifier | Accessibility |
|---|---|
| `public` | Accessible wherever the object/interface permits |
| `protected` | Accessible within the class and derived classes |
| `private` | Accessible within the class and its friends |

### Constructors

```cpp
class Person {
public:
    std::string name;

    Person(std::string n) {
        name = n;
    }
};
```

### Initializer lists

```cpp
class Person {
private:
    std::string name;

public:
    Person(std::string n) : name(n) {}
};
```

### Destructors

```cpp
class Person {
public:
    ~Person() {
        std::cout << "Object destroyed";
    }
};
```

### Inheritance

```cpp
class Animal {
public:
    void eat() {}
};

class Dog : public Animal {
public:
    void bark() {}
};
```

### Polymorphism

```cpp
class Animal {
public:
    virtual void sound() {
        std::cout << "Animal sound";
    }

    virtual ~Animal() = default;
};

class Dog : public Animal {
public:
    void sound() override {
        std::cout << "Bark";
    }
};
```

### Abstract classes

```cpp
class Shape {
public:
    virtual double area() const = 0;
    virtual ~Shape() = default;
};
```

### Static members

```cpp
class Counter {
public:
    inline static int count = 0;
};
```

### Friend functions

```cpp
class Example {
private:
    int value = 10;

    friend void show(const Example& obj);
};

void show(const Example& obj) {
    std::cout << obj.value;
}
```

---

# 12. Memory Management

### Dynamic allocation

```cpp
int* ptr = new int(10);

delete ptr;
```

### Dynamic arrays

```cpp
int* numbers = new int[5];

delete[] numbers;
```

### Smart pointers (C++11)

Smart pointers automate object lifetime management.

```cpp
#include <memory>
```

#### unique_ptr

```cpp
std::unique_ptr<int> ptr =
    std::make_unique<int>(10);
```

#### shared_ptr

```cpp
std::shared_ptr<int> ptr =
    std::make_shared<int>(10);
```

#### weak_ptr

```cpp
std::weak_ptr<int> weak = ptr;
```

### Stack vs Heap

| Stack | Heap |
|---|---|
| Automatic storage duration | Dynamic storage duration |
| Lifetime tied to scope | Lifetime controlled by ownership |
| Typically faster allocation | More flexible allocation |
| Limited size | Larger available allocation space |

Prefer automatic objects and smart pointers over manual `new` and `delete`.

---

# 13. Standard Template Library (STL)

The STL provides reusable containers, algorithms, and iterators.

### Common containers

| Container | Purpose |
|---|---|
| `vector` | Dynamic array |
| `array` | Fixed-size array |
| `list` | Doubly linked list |
| `forward_list` | Singly linked list |
| `deque` | Double-ended queue |
| `stack` | LIFO structure |
| `queue` | FIFO structure |
| `priority_queue` | Priority-based queue |
| `set` | Ordered unique values |
| `map` | Ordered key-value pairs |
| `unordered_set` | Hash-based unique values |
| `unordered_map` | Hash-based key-value pairs |

### vector

```cpp
std::vector<int> v = {3, 1, 2};

v.push_back(4);
v.pop_back();

std::sort(v.begin(), v.end());
```

### map

```cpp
#include <map>

std::map<std::string, int> ages;

ages["John"] = 25;
ages["Alice"] = 30;
```

### unordered_map

```cpp
#include <unordered_map>

std::unordered_map<std::string, int> data;

data["score"] = 100;
```

### set

```cpp
#include <set>

std::set<int> values = {1, 2, 3};

values.insert(4);
values.erase(2);
```

### Iterators

```cpp
std::vector<int> numbers = {1, 2, 3};

for (auto it = numbers.begin();
     it != numbers.end(); ++it) {

    std::cout << *it;
}
```

### Common algorithms

```cpp
#include <algorithm>

std::sort(v.begin(), v.end());
std::reverse(v.begin(), v.end());

std::find(v.begin(), v.end(), 3);
std::count(v.begin(), v.end(), 3);

std::max(10, 20);
std::min(10, 20);
```

### Numeric algorithms

```cpp
#include <numeric>

int total = std::accumulate(
    v.begin(), v.end(), 0
);
```

---

# 14. Templates

Templates allow generic programming.

### Function templates

```cpp
template <typename T>
T add(T a, T b) {
    return a + b;
}
```

Usage:

```cpp
int result = add(2, 3);
double value = add(2.5, 3.5);
```

### Class templates

```cpp
template <typename T>
class Box {
public:
    T value;

    Box(T v) : value(v) {}
};
```

Usage:

```cpp
Box<int> box(10);
```

### Multiple template parameters

```cpp
template <typename T, typename U>
class Pair {
public:
    T first;
    U second;
};
```

### Non-type template parameters

```cpp
template <typename T, int Size>
class Array {
public:
    T data[Size];
};
```

### Variadic templates

```cpp
template <typename... Args>
void print(Args... args) {
    (std::cout << ... << args);
}
```

---

# 15. Exception Handling

Exceptions handle runtime errors.

### try / catch

```cpp
try {
    throw std::runtime_error("Something went wrong");
}
catch (const std::exception& e) {
    std::cerr << e.what();
}
```

### Multiple catch blocks

```cpp
try {
    // Operations
}
catch (const std::invalid_argument& e) {
    std::cerr << e.what();
}
catch (const std::exception& e) {
    std::cerr << e.what();
}
```

### Throwing exceptions

```cpp
throw std::runtime_error("Error");
```

### noexcept

```cpp
void process() noexcept {
    // Non-throwing operation
}
```

---

# 16. File Handling

C++ provides file streams through `<fstream>`.

### Writing files

```cpp
#include <fstream>

std::ofstream file("data.txt");

file << "Hello World";

file.close();
```

### Reading files

```cpp
std::ifstream file("data.txt");

std::string line;

while (std::getline(file, line)) {
    std::cout << line << '\n';
}
```

### Append mode

```cpp
std::ofstream file(
    "data.txt",
    std::ios::app
);

file << "New line\n";
```

### Binary files

```cpp
std::ofstream file(
    "data.bin",
    std::ios::binary
);
```

---

# 17. Lambda Expressions

Lambdas define anonymous functions.

### Basic lambda

```cpp
auto greet = []() {
    std::cout << "Hello";
};

greet();
```

### Parameters

```cpp
auto add = [](int a, int b) {
    return a + b;
};
```

### Capture by value

```cpp
int x = 10;

auto lambda = [x]() {
    return x;
};
```

### Capture by reference

```cpp
int x = 10;

auto lambda = [&x]() {
    x++;
};
```

### Capture everything

```cpp
[=] {}; // Capture by value
[&] {}; // Capture by reference
```

### Generic lambdas (C++14)

```cpp
auto add = [](auto a, auto b) {
    return a + b;
};
```

### Mutable lambdas

```cpp
int x = 10;

auto lambda = [x]() mutable {
    x++;
};
```

---

# 18. Modern C++ Features

### Move semantics (C++11)

```cpp
std::string a = "Hello";

std::string b = std::move(a);
```

### Rvalue references

```cpp
void process(std::string&& text) {
    // Uses an rvalue reference
}
```

### Structured bindings (C++17)

```cpp
std::pair<int, std::string> data = {
    1, "Hello"
};

auto [id, name] = data;
```

### std::optional (C++17)

```cpp
#include <optional>

std::optional<int> getValue() {
    return 10;
}
```

### std::variant (C++17)

```cpp
#include <variant>

std::variant<int, double, std::string> value;

value = 10;
value = "Hello";
```

### std::any (C++17)

```cpp
#include <any>

std::any value = 10;

value = std::string("Hello");
```

### if constexpr (C++17)

```cpp
template <typename T>
void process(T value) {
    if constexpr (std::is_integral_v<T>) {
        std::cout << "Integer";
    }
}
```

### Concepts (C++20)

```cpp
#include <concepts>

template <std::integral T>
T add(T a, T b) {
    return a + b;
}
```

### Ranges (C++20)

```cpp
#include <ranges>
#include <vector>

std::vector<int> numbers = {1, 2, 3, 4, 5};

auto result = numbers
    | std::views::filter([](int n) {
        return n % 2 == 0;
    });
```

### Coroutines (C++20)

```cpp
#include <coroutine>
```

Coroutines use special keywords:

```cpp
co_await;
co_yield;
co_return;
```

They require a suitable coroutine return type and supporting machinery.

### Modules (C++20)

```cpp
export module MyModule;

export int add(int a, int b) {
    return a + b;
}
```

---

# 19. Advanced C++ Syntax

### Namespaces

```cpp
namespace MyNamespace {
    int value = 10;
}

int x = MyNamespace::value;
```

### Nested namespaces

```cpp
namespace Company::Project {
    int version = 1;
}
```

### Operator overloading

```cpp
class Number {
public:
    int value;

    Number operator+(const Number& other) const {
        return {value + other.value};
    }
};
```

### Virtual functions

```cpp
virtual void execute();
```

### Override and final

```cpp
void execute() override;

class FinalClass final {};
```

### Explicit constructors

```cpp
class Number {
public:
    explicit Number(int value) {}
};
```

### Deleted functions

```cpp
class Example {
public:
    Example(const Example&) = delete;
};
```

### Defaulted functions

```cpp
class Example {
public:
    Example() = default;
};
```

### Type casting

```cpp
static_cast<int>(value);
dynamic_cast<Derived*>(base);
const_cast<int*>(ptr);
reinterpret_cast<std::uintptr_t>(ptr);
```

### decltype

```cpp
int x = 10;

decltype(x) y = 20;
```

### Type traits

```cpp
#include <type_traits>

std::is_integral_v<int>;
std::is_pointer_v<int*>;
std::is_same_v<int, int>;
```

### Alignment

```cpp
alignas(16) int value;
alignof(int);
```

---

# 20. Preprocessor Directives

Preprocessor directives are processed before compilation.

### Include

```cpp
#include <iostream>
#include "myheader.h"
```

### Macros

```cpp
#define PI 3.14159
#define SQUARE(x) ((x) * (x))
```

Prefer `constexpr` functions over macros for ordinary typed computations.

### Conditional compilation

```cpp
#ifdef DEBUG
    std::cout << "Debug mode";
#endif
```

### Include guards

```cpp
#ifndef MY_HEADER_H
#define MY_HEADER_H

// Header contents

#endif
```

### Pragma once

```cpp
#pragma once
```

### Undefine macros

```cpp
#undef PI
```

---

# 21. Less Common Language Features

These features are useful in specialized libraries, systems programming, generic programming, and low-level development.

### Union

Allows multiple members to share storage.

```cpp
union Data {
    int integer;
    float decimal;
    char character;
};
```

### Bit fields

```cpp
struct Flags {
    unsigned int enabled : 1;
    unsigned int mode : 3;
};
```

### Volatile

```cpp
volatile int hardwareRegister;
```

Used in certain low-level and hardware-facing contexts. It does not provide thread synchronization.

### Thread-local storage

```cpp
thread_local int counter = 0;
```

### Register storage specifier

`register` is obsolete in modern C++ and was removed in C++17.

### Goto

```cpp
goto end;

end:
    std::cout << "Finished";
```

Generally avoid `goto` in ordinary application code.

### Static assertions

```cpp
static_assert(sizeof(int) >= 2);
```

### User-defined literals

```cpp
long double operator"" _km(long double value) {
    return value * 1000.0L;
}

auto distance = 5.0_km;
```

### Three-way comparison (C++20)

```cpp
#include <compare>

auto result = (10 <=> 20);
```

### Explicit object parameters (C++23)

```cpp
struct Example {
    void print(this const Example& self) {
        // Explicit object parameter
    }
};
```

### consteval (C++20)

```cpp
consteval int square(int x) {
    return x * x;
}
```

### constinit (C++20)

```cpp
constinit int globalValue = 100;
```

### Placement new

```cpp
#include <new>

alignas(int) char buffer[sizeof(int)];

int* ptr = new (buffer) int(42);

ptr->~int();
```

Placement new constructs an object in already allocated storage. Its lifetime and storage management must be handled correctly.

---

# 22. Recommended Learning Order

The following sequence prioritizes practical knowledge over language complexity.

| Priority | Topics | Importance |
|---|---|---|
| 1 | Variables, data types, operators | Essential |
| 2 | Input/output | Essential |
| 3 | Conditions and loops | Essential |
| 4 | Functions | Essential |
| 5 | Arrays and strings | Essential |
| 6 | References and pointers | Very high |
| 7 | Classes and objects | Very high |
| 8 | STL containers and algorithms | Very high |
| 9 | Memory management and smart pointers | Very high |
| 10 | Inheritance and polymorphism | High |
| 11 | Templates | High |
| 12 | Exceptions and file handling | High |
| 13 | Lambdas and move semantics | High |
| 14 | Modern C++ features | Medium |
| 15 | Advanced type system and metaprogramming | Specialized |
| 16 | Preprocessor and low-level features | Specialized |
| 17 | Coroutines, modules, placement new | Specialized |

---

# 23. Useful C++ Standard Library Headers

| Header | Purpose |
|---|---|
| `<iostream>` | Input and output |
| `<string>` | String manipulation |
| `<vector>` | Dynamic arrays |
| `<array>` | Fixed-size arrays |
| `<algorithm>` | Sorting and searching |
| `<numeric>` | Numeric algorithms |
| `<map>` | Ordered key-value storage |
| `<unordered_map>` | Hash-based key-value storage |
| `<set>` | Ordered unique elements |
| `<memory>` | Smart pointers |
| `<utility>` | Move semantics and utilities |
| `<functional>` | Function objects |
| `<fstream>` | File handling |
| `<sstream>` | String streams |
| `<iomanip>` | Output formatting |
| `<cmath>` | Mathematical functions |
| `<limits>` | Numeric limits |
| `<optional>` | Optional values |
| `<variant>` | Type-safe alternatives |
| `<tuple>` | Multiple values |
| `<thread>` | Threading |
| `<mutex>` | Synchronization |
| `<chrono>` | Time utilities |
| `<filesystem>` | Filesystem operations |
| `<ranges>` | Range operations |

---

# 24. Compilation

Compile a C++ program using GCC:

```bash
g++ main.cpp -o main
```

Run:

```bash
./main
```

Specify a C++ standard:

```bash
g++ -std=c++20 main.cpp -o main
```

Enable useful warnings:

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic main.cpp -o main
```

---

# Conclusion

This README provides a practical overview of C++ syntax, starting with the constructs used in everyday programming and progressing toward specialized language features.

**Recommended approach:** Master the fundamentals, become comfortable with the STL and object-oriented programming, then learn modern C++ and advanced language features as your projects require them.

C++ is a large language. Understanding when and why to use a feature is just as important as knowing its syntax.
