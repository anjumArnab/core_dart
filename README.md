# Core Dart

## Introduction
Dart is a modern, open-source programming language developed by Google in 2011. It was designed for building fast, scalable, and cross-platform applications, particularly for the web, mobile, and desktop. Initially focused on replacing JavaScript for web development, Dart gained significant popularity after the introduction of Flutter, Google’s UI toolkit for creating natively compiled applications from a single codebase. Dart is object-oriented, class-based, and uses a C-style syntax, making it familiar to developers from Java or JavaScript backgrounds. Key features of Dart include sound typing, asynchronous programming with `async` and `await`, garbage collection, just-in-time and ahead-of-time compilation, and a rich standard library. Its ability to compile to native code and JavaScript makes it versatile and efficient for both frontend and backend development.

**Development & Deployment**
| Platform | Development | Deployment |
|---------|------------|-----------|
| Desktop & Mobile | JIT + DVM | AOT + runtime |
| Web | dartdevc | dart2js |
 
**JIT compilation:**  Compiles the program’s source code into machine code **at runtime** (while the program is running). It allows **faster development cycles** since changes can be tested immediately without full recompilation. JIT is mainly used during **development** for features like **hot reload** in Flutter. However, it can cause slightly slower startup times because compilation happens on the device.
  
**AOT compilation:** Converts the source code into **native machine code before execution**. This makes the app **run faster** and **start instantly**, since no compilation occurs at runtime. AOT is used for **production builds** in Flutter to deliver high performance and optimized executables. The trade-off is longer build times during compilation and larger binary sizes.

**Compile Time:** The phase when your code is translated from a high-level language (like Dart, C, or Java) into machine-readable code (binary or intermediate form). It happens before the program is executed. Tasks that happen here:
-   Syntax checking (missing semicolon, wrong keyword, etc.)
-   Type checking (e.g., assigning a _String_ to an _int_ variable in strongly typed languages)
-   Converting source code into executable code or bytecode

Errors found: Compile-time errors

Examples:
- ```int x = "hello"; // type mismatch```
- Missing semicolon ;
- Calling a function that doesn’t exist

**Run Time:** The phase when the program is actually running (executing instructions on the CPU). It happens after compilation (or interpretation, in some languages).

Tasks that happen here:
-   Memory allocation
-   Variable initialization 
-   Executing logic, loops, conditions, etc.

Errors found: Run-time errors

Examples:
- Dividing by zero (10 / 0)
- Accessing an invalid array index
- Null pointer exceptions
- Running out of memory

## Variables

-   Used to store data
-   Stores the reference of an object
 
### Creating variables

Type annotation
``` dart
int age = 0;
double price = 0;
List<String> values = [];
```
Using `var` keyword
``` dart
var name = 'Arnab';       // inferred String
var age = 0;              // inferred int
var values = <String>[];  // inferred List<String>

var uninitialized;        // dynamic (no initializer)
```
Using `dynamic` keyword
``` dart
dynamic name;   // can hold any value
dynamic age;
dynamic values;
```
**var vs dynamic**
| var | dynamic |
| --- | --- |
| A keyword, not a type. The declared type is inferred from the initializer. | A real type. |
| With a non-null initializer, the inferred type is non-nullable: `var name = 'Arnab';` is `String`. | Turns off static type checking; any member can be called at compile time. |
| Without an initializer the variable is `dynamic`: `var value;`. | Type mistakes surface at runtime as `NoSuchMethodError`, `TypeError`, etc. |
| Use when the initializer makes the type obvious. | Use for values whose shape is only known at runtime, such as decoded JSON. |

`var` is only a request for inference. It does not make a variable nullable. To allow `null`, add `?` to the type: `String? name;`.

``` dart
void main() {
  var name = "Arnab"; // inferred as String
  // name = 10; // Intentional error: can't assign int to String.
  name = "Sakib"; // allowed
  print(name); // Sakib

  dynamic data = "Arnab";
  data = 10; // allowed
  data = true; // allowed
  print(data); // true
}

```
``` dart
// A function without a return type is allowed; its return type is dynamic.
test() {
}

// Intentional error: var is a variable keyword, not a return type.
// var test() {
// }
```
``` dart
void main() {
  var x = 10;
  print(x + 1); // 11
  // print(x.toUpperCase()); // Intentional error: int has no toUpperCase.
}

void dynamicExample() {
  dynamic x = 10;
  print(x + 1); // 11
  // print(x.toUpperCase()); // Compiles, then throws NoSuchMethodError at runtime.
}
```
**final**

Meaning: Can only be assigned once.

When value is set: At run time (when the program runs).

Flexibility: The value can be calculated dynamically (not known at compile time).
``` dart
void main() {
  final DateTime now = DateTime.now(); // valid
  print(now);
}
```
Here now gets its value only when the program runs.

**const**

Meaning: A compile-time constant.

When value is set: At compile time (before the program runs).

Flexibility: Must be a fixed, immutable value known during compilation.
``` dart
const pi = 3.1416; // valid
// const time = DateTime.now(); // Intentional error: not known at compile time.
```
## Comments
``` dart
// Single line comment
/*
Multiline comment
*/
/// Documentation comment
// TODO: comment
```
## Data types

Single value type: Numbers (integers and doubles), Strings, Booleans

Multi value type: List, Set, Map, Enum
### int
Used to represent whole numbers. On native platforms, `int` is a 64-bit two's-complement integer, so its range is **-2^63 to 2^63 - 1**. On the web, `int` is a JavaScript number (a 64-bit floating-point value), so only integers up to **2^53 - 1** are exact; larger values silently lose precision. Bitwise operations on the web are performed on 32-bit values.

``` dart
void main() {
  final int maxNative = 9223372036854775807;
  print(maxNative + 1); // -9223372036854775808 on the VM (wraps around)

  // On the web, this comparison is true because 2^53 + 1 is not representable.
  print(9007199254740993 == 9007199254740992);
}
```
``` dart
void main() {
  int x = 5;
  // Common properties
  print(x.isEven); // false
  print(x.isOdd); // true
  print(x.bitLength); // 3 (binary of 5 is 101)
  print(x.sign); // 1

  // Common methods
  print(x.abs()); // 5
  print(x.compareTo(8)); // -1 (less than 8)
  print(x.remainder(2)); // 1
  print(x.toDouble()); // 5.0
  print(x.toString()); // "5"
  print(x.toRadixString(2)); // "101" (binary)
  print(x.gcd(10)); // 5
  print((-1).toUnsigned(8)); // 255
  print((255).toSigned(8)); // -1
  print((7 ~/ 2)); // 3 (integer division)

  // Bitwise operations
  int a = 5; // 0101
  int b = 3; // 0011
  print(a & b); // 1 (AND)
  print(a | b); // 7 (OR)
  print(a ^ b); // 6 (XOR)
  print(~a); // -6 (NOT)
  print(a << 1); // 10 (shift left)
  print(a >> 1); // 2 (shift right)
}

```

### double

Used to represent fractional numbers. Supports 64-bit as specified by the IEEE 754 standard.
``` dart
void main() {
  double y = 5.75;

  // Common properties
  print(y.isFinite); // true
  print(y.isInfinite); // false
  print(y.isNaN); // false
  print(y.sign); // 1

  // Common methods
  print(y.abs()); // 5.75
  print(y.ceil()); // 6
  print(y.floor()); // 5
  print(y.round()); // 6
  print(y.truncate()); // 5
  print(y.clamp(3.0, 5.0)); // 5.0 (restricts value between 3 and 5)
  print(y.remainder(2)); // 1.75
  print(y.toInt()); // 5
  print(y.toString()); // "5.75"
  print(y.toStringAsFixed(1)); // "5.8"
  print(y.toStringAsPrecision(3)); // "5.75"
  print(y.compareTo(6.0)); // -1 (less than 6)
  print(y + 2.25); // 8
  print(y * 2); // 11.5
  print(y / 2); // 2.875

  // Special values
  double nanValue = double.nan;
  double infValue = double.infinity;
  double negInf = double.negativeInfinity;
  print(nanValue.isNaN); // true
  print(infValue.isInfinite); // true
  print(negInf.isInfinite); // true
}

``` 

### String
An object of class String holds a sequence of UTF-16 code units
``` dart
void main() {
  String s = "Hello World";

  // Common properties
  print(s.length); // 11
  print(s.isEmpty); // false
  print(s.isNotEmpty); // true
  print(s.codeUnits); // [72, 101, 108, 108, 111, 32, 87, 111, 114, 108, 100]
  print(s.runtimeType); // String

  // Common methods
  print(s.toUpperCase()); // "HELLO WORLD"
  print(s.toLowerCase()); // "hello world"
  print(s.contains("World")); // true
  print(s.startsWith("Hello")); // true
  print(s.endsWith("ld")); // true
  print(s.indexOf("o")); // 4
  print(s.lastIndexOf("o")); // 7
  print(s.substring(0, 5)); // "Hello"
  print(s.replaceAll("l", "*")); // "He**o Wor*d"
  print(s.replaceFirst("o", "0")); // "Hell0 World"
  print(s.split(" ")); // ["Hello", "World"]
  print(s.trim()); // "Hello World" (no extra spaces removed here)
  print(" Dart ".trim()); // "Dart" (spaces removed)
  print(s.padLeft(15, '*')); // "***Hello World"
  print(s.padRight(15, '*')); // "Hello World***"

  // String interpolation
  String name = "Arnab";
  int age = 22;
  print("My name is $name and I am $age years old.");
  // "My name is Arnab and I am 22 years old."

  // String to number conversion
  String numStr = "42";
  print(int.parse(numStr)); // 42
  print(double.parse("3.14")); // 3.14

  // Number to string
  int n = 100;
  print(n.toString()); // "100"
}

```

### List
Ordered collection of index-based values. The index starts from zero. Duplicate elements are allowed. Supports generics. Allow same & different types of values. Can be growable  ```var values = []```, ```var values = List.empty(growable: true)``` or fixed length list ```var values = List.empty(_)```. List implements iterable.
``` dart
void main() {
  // Creating Lists
  var values = [10, 20, 30];
  List<dynamic> fruits = ['Apple', 'Orange', 'Cherry', 10];
  List<int> nums = [10, 35, 55];

  // Fixed-length list
  var items = List.filled(5, 1, growable: false); // [1, 1, 1, 1, 1]

  // Immutable list
  const List<int> immutableNums = [10, 35, 55];

  // Generated list
  var generatedItems = List.generate(5, (int index) => index * index); // [0, 1, 4, 9, 16]

  // Creating list from another list
  List<int> originalItems = [1, 3, 5, 7, 9];

  // Using List.from (runtime type check)
  // Note: This will throw at runtime if type doesn't match
  List<String> itemsFrom = List<String>.from(
    ['A', 'B', 'C'],
  );

  print(values); // [10, 20, 30]
  print(fruits); // [Apple, Orange, Cherry, 10]
  print(nums); // [10, 35, 55]
  print(items); // [1, 1, 1, 1, 1]
  print(immutableNums); // [10, 35, 55]
  print(generatedItems); // [0, 1, 4, 9, 16]
  print(itemsFrom); // [A, B, C]

  // Using List.of (compile-time type check)
  // Uncommenting the below line would show compile-time error
  // List<String> itemsOf = List<String>.of(originalItems);

  // Accessing list elements
  print(originalItems[1]);        // 3
  print(originalItems.elementAt(1)); // 3

  // Iterating through a list
  List<String> animals = ['Tiger', 'Cat', 'Giraffe'];

  // Using traditional for loop
  for (int i = 0; i < animals.length; i++) {
    print(animals[i]);
  }

  // Using for-in loop
  for (var animal in animals) {
    print(animal);
  }

  // Using forEach with a lambda
  animals.forEach((animal) {
    print(animal);
  });
}
```

#### Features of Lists in Dart

- ```if``` and ```for``` in List Construction: You can use ```if``` and ```for``` inside a list literal to conditionally or dynamically build lists.
``` dart
void main() {
  bool addMore = true;
  List<int> numbers = [1, 2, if (addMore) 3, for (int i = 4; i <= 6; i++) i];
  print(numbers); // [1, 2, 3, 4, 5, 6]
}
```
- Spread Operator: Use ... to insert all elements from one list into another easily. It checks type mismatch at compile time.
``` dart
void main() {
  List<int> a = [1, 2, 3];
  List<int> b = [0, ...a, 4, 5];
  print(b); // [0, 1, 2, 3, 4, 5]
}
```

- Range Error: Accessing an index outside the valid range causes a ```RangeError```.  
``` dart
void main() {
  List<String> fruits = ['apple', 'banana'];
  print(fruits[1]); // Works
  print(fruits[2]); // Throws RangeError
}
```

- Modification in ```for-in``` or ```forEach``` Loops: You cannot modify list elements directly using ```for-in``` or ```forEach```. Use a normal for loop instead.
``` dart
void main() {
  List<int> nums = [1, 2, 3];

  for (var n in nums) {
    n *= 2; // Changes only the local loop variable.
    print(n); // 2, then 4, then 6
    print(nums); // [1, 2, 3] on every iteration
  }
  print(nums); // [1, 2, 3]

  for (int i = 0; i < nums.length; i++) {
    nums[i] *= 2; // Modifies original list
  }
  print(nums); // [2, 4, 6]
}
```

- List is an Abstract Class: List is abstract; its constructors are factory constructors that return concrete implementations.
``` dart
void main() {
  List<int> list1 = List.empty(growable: true); // Creates a growable list
  list1.addAll([1, 2, 3]);
  print(list1); // [1, 2, 3]
}
```

- List of Lists (Matrix): You can store lists inside another list, creating a 2D structure. 
``` dart
void main() {
  List<List<int>> matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9],
  ];
  print(matrix[1][2]); // 6
}
```

- Default null values for uninitialized length: Increasing a fixed-length list’s size introduces null values in uninitialized positions.
``` dart
void main() {
  List<int?> list = List.filled(2, 10, growable: true);
  list.length = 4; // Expands list
  print(list); // [10, 10, null, null]
}
```

**List Properties**
``` dart
void main() {
  List<int> numbers = [10, 20, 30, 40];
  print(numbers.length); // 4
  print(numbers.first); // 10
  print(numbers.last); // 40
  print(numbers.isEmpty); // false
  print(numbers.isNotEmpty); // true
  var reversedList = numbers.reversed.toList();
  print(reversedList); // [40, 30, 20, 10]
}
```

**Methods for Adding Elements**
``` dart
void main() {
  List<int> list = [1, 2, 3];
  list.add(4); // [1, 2, 3, 4]
  list.insert(1, 10); // [1, 10, 2, 3, 4]
  list.addAll([5, 6]); // [1, 10, 2, 3, 4, 5, 6]
  list.insertAll(2, [7, 8]); // [1, 10, 7, 8, 2, 3, 4, 5, 6]
  print(list);
}
```

**Methods for Removing Elements**
``` dart
void main() {
  List<int> list = [1, 2, 3, 4, 5, 6, 7, 8, 9];
  list.removeAt(2); // removes element at index 2 [1, 2, 4, 5, 6, 7, 8, 9]
  list.remove(6); // removes first occurrence of 6 [1, 2, 4, 5, 7, 8, 9]
  list.removeLast(); // removes last element [1, 2, 4, 5, 7, 8]
  list.removeRange(1, 3); // removes elements at indices 1 and 2 [1, 5, 7, 8]
  list.removeWhere((n) => n < 6); // removes elements < 6 [7, 8]
  list.retainWhere((n) => n == 7); // keeps only elements == 7 [7]
  list.clear(); // removes all elements []
  print(list);
}
```

**Utility and Searching Methods**
``` dart
void main() {
  List<int> list = [5, 2, 8, 2, 9, 5];

  print(list.indexOf(2)); // returns index of first occurrence of 2 is 1
  print(list.lastIndexOf(5)); // returns index of last occurrence of 5 is 5
  list.sort(); // [2, 2, 5, 5, 8, 9]
  list.shuffle(); // random order
  print(list.sublist(1, 4)); // returns portion of list (end index excluded)
  print(list.where((n) => n > 5).toList()); // elements > 5
  print(list.whereType<int>()); // only elements of int type
}
```

**Iteration and Transformation Methods**
``` dart
void main() {
  List<int> numbers = [1, 2, 3, 4];
  var squared = numbers.map((n) => n * n).toList();
  print(squared); // [1, 4, 9, 16]

  int sum = numbers.reduce(
    (a, b) => a + b,
  ); // combines all elements of a list into a single value
  print(sum); // 10
  int product = numbers.fold(
    1,
    (a, b) => a * b,
  ); // similar to reduce, but allows specifying an initial value
  print(product); // 24
  print(numbers.toSet()); // {1, 2, 3, 4}
  print(numbers.asMap()); // {0: 1, 1: 2, 2: 3, 3: 4}
}
```

**Condition Checking Methods**
``` dart
void main() {
  List<int> list = [10, 20, 30, 40];
  print(list.every((n) => n > 5)); // true (all > 5)
  print(list.any((n) => n == 20)); // true (at least one is 20)
}
```

### Set

A Set is a collection of unique elements. The default `Set` implementation is a `LinkedHashSet`, which preserves insertion order. It is not sorted, and it has no index operator.
``` dart
void main() {
  var numbers = {10, 20, 30};
  numbers.add(20); // duplicate ignored
  numbers.add(10);
  print(numbers); // {10, 20, 30} insertion order kept
  print(numbers.runtimeType); // LinkedHashSet<int>
}
```

**Key limitations**
``` dart
void main() {
  var items = {10, 20, 30};

  // No index access
  // print(items[0]); // Intentional error: Set has no index operator.

  // To modify, remove and re-add
  items.remove(20);
  items.add(50);
  print(items); // {10, 30, 50}
}
```

**Creating a Set**
| Method | Example Code |
| --- | --- |
| Empty Set | ```Set<int> emptySet = {}; // Without type, {} defaults to a Map``` |
| Set with Initial Values | ```var names = {'Mark', 'Alex', 'James'};``` |
| From another Set (no type check) | ```var set1 = Set.from([1, 2, 3, 3]); print(set1); // {1, 2, 3}``` |
| From another Set (type checked) | ```var set2 = Set.of([1, 2, 3]);``` |
| Unmodifiable Set | ```var fixed = Set.unmodifiable([1, 2, 3]); fixed.add(4); // Error``` |


**Special Features**
- `if` and `for` in Construction
``` dart
void main() {
  bool includeExtra = true;
  var values = {
    1,
    2,
    if (includeExtra) 3,
    for (var i in [4, 5]) i,
  };
  print(values); // {1, 2, 3, 4, 5}
}
``` 

- Spread Operator
``` dart
void main() {
  var base = {1, 2, 3};
  var extended = {...base, 4, 5};
  print(extended); // {1, 2, 3, 4, 5}
}
```

- Range Error
``` dart
void main() {
  var set = {10, 20, 30};
  print(set.elementAt(1)); // Works
  // print(set.elementAt(5)); // RangeError
}
```
- Constant (Immutable) Set
``` dart
void main() {
  const fixed = {1, 2, 3};
  // fixed.add(4); // Intentional error: cannot modify a const Set.
  print(fixed); // {1, 2, 3}
}
```

- Iteration and Modification
``` dart
void main() {
  var colors = {'red', 'green', 'blue'};
  for (var c in colors) {
    print(c);
  }
  colors.forEach((c) => print(c.toUpperCase()));

  // Access using elementAt()
  for (int i = 0; i < colors.length; i++) {
    print(colors.elementAt(i));
  }

  var nums = {1, 2, 3};
  for (var n in nums) {
    n *= 2; // No effect on original set
    print(n); // 2, then 4, then 6
  }
  print(nums); // {1, 2, 3}
}
```

**Set Properties**
``` dart
void main() {
  var items = {'apple', 'banana', 'cherry'};

  print(items.length); // 3
  print(items.first); // apple
  print(items.last); // cherry
  print(items.isEmpty); // false
  print(items.isNotEmpty); // true
}
```

**Methods for Adding and Removing Elements**
``` dart
void main() {
  var setA = {1, 2, 3};

  setA.add(4); // Adds 4
  setA.add(2); // Duplicate ignored
  setA.addAll({5, 6}); // Adds multiple elements
  setA.remove(3); // Removes element 3
  setA.removeAll({1, 6}); // Removes all matching elements
  setA.clear(); // Empties the set
  print(setA); // {}
}
```

**Methods for Conditional Removal/Retention**
``` dart
void main() {
  var numbers = {10, 20, 30, 40, 50};
  numbers.removeWhere((n) => n < 30); // Removes values < 30
  print(numbers); // {30, 40, 50}

  numbers.retainWhere((n) => n >= 40); // Keeps only values >= 40
  print(numbers); // {40, 50}
  numbers.retainAll({50, 60, 70}); // Keeps only 50 (common element)
  print(numbers); // {50}
}
```

**Methods for Checking and Looking Up Elements**
``` dart
void main() {
  var fruits = {'apple', 'banana', 'orange'};

  print(fruits.elementAt(1)); // banana
  print(fruits.contains('apple')); // true
  print(fruits.containsAll({'apple', 'grape'})); // false
  print(fruits.lookup('banana')); // banana
  print(fruits.lookup('grape')); // null
}
```

**Methods for Filtering and Transformation**
``` dart
void main() {
  var words = {'dart', 'flutter', 'set', 'class'};

  var shortWords = words.where((w) => w.length <= 4).toSet();
  print(shortWords); // {dart, set}

  var onlyStrings = words.whereType<String>().toSet();
  print(onlyStrings); // {dart, flutter, set, class}

  var upperCase = words.map((w) => w.toUpperCase()).toSet();
  print(upperCase); // {DART, FLUTTER, SET, CLASS}
}
```

**Mathematical Set Operations**
``` dart
void main() {
  var set1 = {1, 2, 3, 4};
  var set2 = {3, 4, 5, 6};
  var unionSet = set1.union(set2);
  print(unionSet); // {1, 2, 3, 4, 5, 6}

  var intersectionSet = set1.intersection(set2);
  print(intersectionSet); // {3, 4}
  var differenceSet = set1.difference(set2);
  print(differenceSet); // {1, 2}
} 
```

**Methods for Reduction and Conversion**
``` dart
void main() {
  var numbers = {1, 2, 3, 4};

  var sum = numbers.reduce((a, b) => a + b);
  print(sum); // 10

  var product = numbers.fold(1, (a, b) => a * b);
  print(product); // 24

  var list = numbers.toList();
  print(list); // [1, 2, 3, 4]

  var setFromList = list.toSet();
  print(setFromList); // {1, 2, 3, 4}
}
```

**Methods for Condition Checking**
``` dart
void main() {
  var setA = {5, 10, 15};

  print(setA.every((n) => n > 0)); // true
  print(setA.any((n) => n == 10)); // true
}
```

**List vs Set**
| List | Set |
| --- | --- |
| Ordered collection. Original order preserved. | Keeps insertion order (default `LinkedHashSet`), but is not sorted. |
| Allows duplicate elements. | Does not allow duplicate elements. |
| Allows index-based access (`list[index]`). | No index-based access. |
| Element value at a specific index can be modified. | Retrieved elements cannot be modified in place; remove and re-add instead. |
| `length` can be modified to add nulls or remove elements. | `length` cannot be modified. |
| Supports sorting, shuffling, reversing. | No default support for sorting, shuffling, reversing. |
| Can convert to Map using `asMap()`. | No built-in support to convert to Map. |
| Can hold multiple `null` values. | Can hold at most one `null` value. |

 

### Map
A Map is a collection of key-value pairs, where each key is unique.
``` dart
void main() {
  var student = {'name': 'Alice', 'age': 22, 'isPassed': true};

  print(student['name']); // Alice
  print(student); // {name: Alice, age: 22, isPassed: true}
}
```

Flavors of Map
-   **LinkedHashMap** Default, maintains insertion order.    
-   **HashMap** Fast lookup, no guaranteed order. 
-   **SplayTreeMap** Automatically sorted by key.
    
``` dart
import 'dart:collection';

void main() {
  var linkedMap = {'a': 1, 'b': 2, 'c': 3}; // LinkedHashMap (default)
  print(linkedMap); // Preserves insertion order

  var hashMap = HashMap(); // Order not guaranteed
  hashMap['x'] = 10;
  hashMap['y'] = 20;
  print(hashMap); // {x: 10, y: 20}

  var treeMap = SplayTreeMap(); // Sorted by key
  treeMap['banana'] = 2;
  treeMap['apple'] = 1;
  treeMap['cherry'] = 3;
  print(treeMap); // {apple: 1, banana: 2, cherry: 3}
}
```

**Importance in Flutter**
Maps are used widely for data storage and transfer:
- SQFLite DB: Query results often return `List<Map<String, dynamic>>`.
- Cloud Firestore: Documents are stored as Maps.
-  JSON (Web APIs): JSON data in Dart is represented as a `Map<String, dynamic>`.

``` dart 
void main() {
  Map<String, dynamic> user = {
    'id': 101,
    'name': 'John',
    'email': 'john@example.com',
  };

  print(user['email']); // john@example.com
}
```

**Key Map Methods**
``` dart
void main() {
  var data = {'a': 1, 'b': 2};

  // putIfAbsent
  data.putIfAbsent('c', () => 3);
  print(data); // {a: 1, b: 2, c: 3}

  // addAll
  data.addAll({'d': 4, 'e': 5});
  print(data); // {a: 1, b: 2, c: 3, d: 4, e: 5}

  // remove
  data.remove('b');
  print(data); // {a: 1, c: 3, d: 4, e: 5}

  // removeWhere
  data.removeWhere((key, value) => value > 3);
  print(data); // {a: 1, c: 3}

  // containsKey / containsValue
  print(data.containsKey('a')); // true
  print(data.containsValue(5)); // false

  // update
  data.update('a', (value) => value + 10);
  print(data); // {a: 11, c: 3}

  // updateAll
  data.updateAll((key, value) => value * 2);
  print(data); // {a: 22, c: 6}
}
```

### Enum
An enum (short for enumeration) is a special type used to define a fixed set of constant values. It helps make code more readable and type-safe.
Enums are implicitly ```const```.
Enum values are singletons.
Enums cannot be extended (no subclasses) and cannot be instantiated manually, but they can use mixins and implement interfaces.
Good for representing finite states like:
-   App theme (light, dark)   
-   Connection state (connected, disconnected) 
-   Order status (pending, shipped, delivered)
    
```enum Direction { north, south, east, west }```

Each value is a constant member of the enum.
Enum values are accessed using dot notation:
```print(Direction.north); // Output: Direction.north```
``` dart
enum Day { monday, tuesday, wednesday, thursday, friday, saturday, sunday }

void main() {
  var today = Day.friday;

  print(today); // Day.friday
  print(today.index); // 4
  print(
    Day.values,
  ); // [Day.monday, Day.tuesday, Day.wednesday, Day.thursday, Day.friday, Day.saturday, Day.sunday]
  print(today.name); // "friday"

  // Switch with enum
  switch (today) {
    case Day.monday:
      print("Start of the week");
      break;
    case Day.friday:
      print("Weekend is near");
      break;
    default:
      print("Regular day");
  }
}
```

**Enums with Associated Values (Enhanced Enums, Dart 2.17+)**
``` dart
enum Role {
  admin("Full Access"),
  user("Limited Access"),
  guest("Read Only");

  final String permission;
  const Role(this.permission);

  void describe() {
    print("Role: $name, Permission: $permission");
  }
}

void main() {
  Role.admin.describe(); // Role: admin, Permission: Full Access
}
```

**Enums with Mixins and Interfaces**
``` dart
mixin Describable {
  String describe();
}

enum Priority with Describable implements Comparable<Priority> {
  low, medium, high;

  @override
  String describe() => 'Priority: $name';

  @override
  int compareTo(Priority other) => index.compareTo(other.index);
}

void main() {
  print(Priority.high.describe()); // Priority: high
  print(Priority.low.compareTo(Priority.high)); // -1
}
```

## Operators in Dart
Operators are symbols that perform operations on values or variables. They can be unary (1 operand), binary (2 operands), or ternary (3 operands).

**Arithmetic Operators**
``` dart
void main() {
  var a = 10, b = 3;

  print(a + b); // 13
  print(a - b); // 7
  print(a * b); // 30
  print(a / b); // 3.333...
  print(a ~/ b); // 3
  print(a % b); // 1
}
```
  

**Relational Operators**

Used for comparison; result is always `bool`.
``` dart
void main() {
  var x = 5, y = 10;

  print(x < y); // true
  print(x >= y); // false
  print(x == y); // false
  print(x != y); // true
}
```

**Logical Operators**
``` dart
void show(bool a, bool b) {
  print(a && b); // false
  print(a || b); // true
  print(!a); // false
}

void main() => show(true, false);
```

**Assignment Operators**
``` dart
void main() {
  var x = 10;
  x += 5; // same as x = x + 5
  print(x); // 15

  x -= 3; // 12
  x *= 2; // 24
  x ~/= 4; // 6
  x %= 4; // 2
}
```

**Increment/Decrement Operators**
``` dart
void main() {
  var n = 5;

  print(n++); // 5 (post-increment: uses value first)
  print(n); // 6
  print(++n); // 7 (pre-increment: increments first)

  print(n--); // 7
  print(--n); // 5
}
```
  
  **Bitwise Operators**
``` dart
void main() {
  var a = 5; // 0101
  var b = 3; // 0011

  print(a & b); // 1 (AND)
  print(a | b); // 7 (OR)
  print(a ^ b); // 6 (XOR)
  print(~a); // -6 (NOT)
  print(a << 1); // 10 (Left shift)
  print(a >> 1); // 2 (Right shift)
}
```

**Conditional (Ternary) Operator**
``` dart
void main() {
  var age = 18;
  var result = (age >= 18) ? 'Adult' : 'Child';

  print(result); // Adult
}
```

**Type Test Operators**
``` dart
void main() {
  Object value = 'Hello';

  print(value is String); // true
  print(value is! int); // true

  dynamic numValue = 42;
  var strValue = numValue as int; // as operator for typecasting
  print(strValue.runtimeType); // int
}
```

**Null Aware Operators**
``` dart
void main() {
  String? name = maybeName();
  print(name ?? 'Guest'); // Guest
  print(name?.length); // null (safe access)

  name ??= 'Alice';
  print(name); // Alice

  List<int>? numbers;
  print([...?numbers]); // [] (null-aware spread)

  runCascade(null); // nothing happens
  runCascade(Person()); // Hello, then Goodbye
}

String? maybeName() => null;

void runCascade(Person? person) {
  person?..sayHello()..sayBye(); // ?.. skips the whole cascade
}

class Person {
  void sayHello() => print('Hello');
  void sayBye() => print('Goodbye');
}
```  

**Cascade Notation Operators**

`..` Used to perform multiple method calls or property assignments on the same object.

`?..` Starts a null-aware cascade. Every `..` in the chain is skipped when the receiver is null. The correct spelling is `?..`, not `..?`. Prevents null reference errors.
``` dart
void main() {
  var list = [10, 20, 30];
  print(list[1]); // [] access 20

  var str = 'Dart';
  print(str.length); // . access 4
  greet('Arnab'); // () function call

  var p = Person()
    ..name = 'Alice'
    ..sayHello(); // .. cascade operator
  print(p.name); // Alice
}

void greet(String name) => print('Hello, $name');

class Person {
  String? name;
  void sayHello() => print('Hello, $name');
}
```

## Null safety in Dart

Null safety is a Dart 2.12+ feature (released in **March 2021**) that prevents variables from holding `null` values by default, ensuring fewer runtime errors. Types are non-nullable unless you add `?`. `var` does not opt out: `var name = 'Arnab';` infers a non-nullable `String`. A `var` with no initializer has static type `dynamic`, so it can hold `null` (and any other value).
``` dart
void main() {
  String name = 'Arnab'; // Non-nullable
  // name = null; // Intentional error: can't assign null to a non-nullable variable.
  print(name);
}
```
| Type | Declaration | Can Store Null? | Example |
| --- | --- | --- | --- |
| Non-Nullable | Must be initialized before use | No | `String name = 'John';` |
| Nullable | Optional initialization | Yes | `String? name;` |

``` dart
String? maybeNickname() => null;

void main() {
  String name = 'Dart'; // non-nullable
  String? nickname = maybeNickname(); // nullable

  print(name.length); // 4
  print(nickname?.length); // null (safe access)
}
```

The value of a non-nullable variable can be assigned to a nullable variable, but the value of a  nullable variable can not be assigned to a non-nullable variable.
``` dart
void doSomething(int y) {
  print(y);
}

void run(int? x) {
  // doSomething(x); // Intentional error: int? is not assignable to int.
  if (x != null) {
    doSomething(x);
  }
  doSomething(x ?? 0);
}

void main() {
  run(3); // 3, then 3
}
```

### Advantages of Null Safety

-   **Saves Time and Effort:** No need for repetitive null checks - the compiler enforces safety.    
-   **Safer Code:** Prevents null reference exceptions both at **compile-time and run-time** (sound null safety).    
-   **Faster Performance:** Compiler optimizations lead to faster, smaller AOT (Ahead-of-Time) code.
    

### Handling Nullable Variables in Non-Nullable Contexts
Nullable variables cannot be directly assigned to non-nullable ones.

**Manual Null Check**
``` dart
void show(String? name) {
  if (name != null) {
    String nonNullName = name;
    print(nonNullName.toUpperCase());
  }
}

void main() => show('Flutter'); // FLUTTER
```

**Default Value Operator (??)**
``` dart
void main() {
  String? name;
  String displayName = name ?? 'Guest';
  print(displayName); // Guest
}
```

**Null Assertion Operator (!)**

By using this I am telling the compiler that the variable absolutely going to have a value.
``` dart
void show(String? name) {
  String upperName = name!.toUpperCase();
  print(upperName); // DART
}

void main() => show('Dart');
```
``` dart
void main() {
  String? name;
  String upperName = name!.toUpperCase(); // Intentional runtime error.
  print(upperName);
}
```
If `name` were null, the code would throw a **runtime error**.

  
**Null Aware Access Operator (?)**

I am telling the compiler if the variable is not null then do your task either show null.
``` dart
void show(String? name) {
  print(name?.length); // null when name is null
}

void main() {
  show(null); // null
  show('Dart'); // 4
}
```

**The `late` Keyword**

`late`  allows you to declare a **non-nullable variable** that is **initialized later**, before use. I am telling the compiler that at this time I do not know the value of the declared variable but it is up to me to initialize the variable before it can be used. Throws _LateInitializationError_ if the variable is not initialized.

***Late Initialization in a Class***
``` dart
class User {
  late String name; // declared but not initialized immediately

  void setName(String newName) {
    name = newName; // initialized later
  }

  void greet() {
    print('Hello, $name');
  }
}

void main() {
  var user = User();
  user.setName('Arnab');
  user.greet(); // Hello, Arnab
}
```

***Lazy Initialization***
``` dart
late String description = getDescription();

String getDescription() {
  print('Function called!');
  return 'Dart is powerful.';
}

void main() {
  print('Program started');
  print(description); // Function runs only when accessed
}
```

***Late with Asynchronous Initialization***
``` dart
late Future<String> data = fetchData();

Future<String> fetchData() async {
  await Future.delayed(Duration(seconds: 2));
  return 'Data loaded';
}

void main() async {
  print(await data);
}
```

## Conditional Statement
Decision-making statements `if else-if` control the flow of execution based on conditions that evaluate to **true** or **false**.
Simple if Statement
Executes a block only when the condition is true.
``` dart
void main() {
  bool condition = true;

  if (condition) {
    print('code runs only if condition is true');
  }
}
```
``` dart
void main() {
  int age = 20;

  if (age >= 18) {
    print('You are an adult.'); // You are an adult.
  }
}
```

### if-else Statement
Executes one block when the condition is true, and another when false.
``` dart
void main() {
  bool condition = true;

  if (condition) {
    print('true block');
  } else {
    print('false block');
  }
}
```
``` dart
void main() {
  int number = 5;

  if (number % 2 == 0) {
    print('Even number');
  } else {
    print('Odd number'); // Odd number
  }
}
```

### Nested if-else

Tests multiple conditions by placing one `if` or `if-else` inside another.
``` dart
void main() {
  bool condition1 = true;
  bool condition2 = false;

  if (condition1) {
    if (condition2) {
      print('both are true');
    } else {
      print('condition1 is true, condition2 is false');
    }
  } else {
    print('condition1 is false');
  }
}
```
``` dart
void main() {
  int a = 20, b = 45, c = 30;

  if (a > b) {
    if (a > c) {
      print('a is largest');
    } else {
      print('c is largest');
    }
  } else {
    if (b > c) {
      print('b is largest');
    } else {
      print('c is largest');
    }
  }
}
```

### else-if Ladder
``` dart
if (condition1) {
// block 1
} else if (condition2) {
// block 2
} else if (condition3) {
// block 3
} else {
// default block
}
```
``` dart
void main() {
  int day = 3;

  if (day == 1) {
    print('Monday');
  } else if (day == 2) {
    print('Tuesday');
  } else if (day == 3) {
    print('Wednesday');
  } else if (day == 4) {
    print('Thursday');
  } else if (day == 5) {
    print('Friday');
  } else if (day == 6) {
    print('Saturday');
  } else if (day == 7) {
    print('Sunday');
  } else {
    print('Invalid day number');
  }
}
```

### Switch-Case Statement

A switch is a multi-way decision-making structure that selects one of several branches based on a single expression. In Dart 3 it is also an expression that can return a value.

**Key Rules and Requirements (Dart 3)**
| Rule | Description |
| --- | --- |
| Implicit Fall-through | Removed. A non-empty case never falls through to the next case. |
| Break Requirement | `break` is optional. It can still exit early, but it is no longer required. |
| Shared Bodies | Empty cases can be stacked; they all run the next non-empty body. |
| Default is Optional | The `default` block runs if no case matches. It is not mandatory in a switch statement. |
| Exhaustiveness | A switch expression must be exhaustive; switches over `enum` and `sealed` types are checked for missing cases. |
| Patterns | Cases accept patterns, guards (`when`), and destructuring. |
| Continue to a Case | `continue label;` can jump to another case label. |

**Switch statement**
``` dart
void main() {
  const day = 'Saturday';

  switch (day) {
    case 'Monday':
      print('Start of the week');
    case 'Saturday':
    case 'Sunday':
      print('Weekend');
    default:
      print('Midweek day');
  }
}
```
Output: `Weekend`. No `break` is needed, and `'Monday'` cannot fall through into the weekend case.

**Switch expression**

A switch expression returns a value. Each arm is `pattern => expression`, arms are comma-separated, and there is no `break` or `return`.
``` dart
enum Status { pending, shipped, delivered }

String describe(Status status) => switch (status) {
      Status.pending => 'Waiting',
      Status.shipped => 'On the way',
      Status.delivered => 'Done',
    };

void main() {
  print(describe(Status.shipped)); // On the way
}
```
This switch is exhaustive because every enum value is covered. Remove one arm and the analyzer reports a missing case.

**Patterns, guards, and a wildcard**
``` dart
String classify(int value) => switch (value) {
      < 0 => 'negative',
      0 => 'zero',
      > 0 when value.isEven => 'positive even',
      _ => 'positive odd',
    };

void main() {
  print(classify(-3)); // negative
  print(classify(0)); // zero
  print(classify(4)); // positive even
  print(classify(5)); // positive odd
}
```
`int` is not sealed, so the wildcard `_` is required to make the switch expression exhaustive. Without it the analyzer reports a non-exhaustive switch.

**`continue` to another case**

Use a labelled `continue` when you intentionally want to run another case body:
``` dart
void main() {
  switch (2) {
    case 1:
      print('one');
      continue second;
    second:
    case 2:
      print('two');
  }
}
```
Output: `two`.

## While & Do-While Loops

### while Loop (Entry Control Loop)

Type: Entry Control Loop - condition checked before the loop body.

Execution: The loop body executes only if the condition is initially true. If the condition is false from the start, the body does not run.

Condition: Must be a Boolean expression (true or false).
``` dart
int i = 1;

while (i <= 3) {
  print(i);
  i++;
}
```

### do-while Loop (Exit Control Loop)
Type: Exit Control Loop - condition checked after executing the loop body.

Execution: The loop body runs first, then the condition is checked.

Key Feature: Guaranteed to execute at least once, regardless of the condition.

Syntax Note: Must include a semicolon (;) at the end of the while condition.
``` dart
int i = 1;

do {
  print(i);
  i++;
} while (i <= 3);
```

**Summary of Differences**
| Feature | while Loop | do-while Loop |
| --- | --- | --- |
| Control | Entry Control Loop | Exit Control Loop |
| Condition Check | At the beginning | At the end |
| Guaranteed Execution | May execute 0 or more times | Executes at least once |


**In short:**
- Use  `while`  when you want the loop to run only if a condition is true from the start.  
- Use `do-while` when you need the loop to run at least once, regardless of the initial condition.

| while | do-while |
| --- | --- |
| Checks the condition **before** executing the loop body. If false initially, the loop body **never runs**. | Executes the loop body **first**, then checks the condition. The loop body **always runs at least once**, even if the condition is false initially. |
``` dart
int i = 5;

while (i < 5) {
  print(i); // This will not run because 5 < 5 is false
  i++;
}
```
``` dart
int i = 5;

do {
  print(i); // This runs once
  i++;
} while (i < 5);
```

## for, for-in, and forEach loops

### The `for` Loop
Used when the number of iterations is known in advance.
``` dart
for (initialization; condition; increment/decrement) {
// loop body
}
for (int i = 0; i < 5; i++) {
  print(i);
}
```

### The `for-in` Loop
Simplifies iteration over collections or other `Iterable` objects. Accesses each element directly, without using an index.
``` dart
for (var element in collection) {
// use element
}
```
Runs once per element; the loop variable holds the current value.
``` dart
var numbers = [1, 2, 3];

for (var n in numbers) {
  print(n);
}
```

### The `forEach` Loop
A higher-order function used to process every element in a collection. Executes a function for each element.
``` dart
collection.forEach((item) {
// operation
});
```
The function must return void. The parameter automatically receives each element. Runs until all elements are processed.
``` dart
var names = ['Alice', 'Bob', 'Charlie'];

names.forEach((name) {
  print(name);
});
```
| Loop Type | Use Case | Index Access | Syntax Style |
| --- | --- | --- | --- |
| for | Fixed number of iterations | Yes | Classic C-style |
| for-in | Iterating over collections | No | Cleaner syntax |
| forEach | Functional-style iteration | No | Uses callback function |
  
####  break  and Labelled break

**What is the `break` Statement?**

Used to  immediately terminate a loop (`for`, `while`, `do-while`) or a `switch` case.
-   **In switch:** Stops execution of the current case and exits the switch block.
-   **In loops:** Exits the loop even if the loop condition is still true. 
-   **Scope:** Valid only inside a loop or switch statement.
    

**Regular `break` in Loops**

-   **Function:** Exits the **innermost** loop that contains it.  
-   **Behavior:** When the `break` executes, control immediately moves outside that loop. 
-   **Limitation:** In **nested loops**, a regular `break` only exits the **inner loop**, not the outer one.
``` dart
for (int i = 1; i <= 5; i++) {
  if (i == 3) {
    break; // exits loop when i == 3
  }
  print(i);
}
// Output: 1, 2

for (int i = 1; i <= 3; i++) {
  for (int j = 1; j <= 3; j++) {
    if (j == 2) {
      break; // exits only inner loop
    }
    print('i: $i, j: $j');
  }
}
// Output:
// i: 1, j: 1
// i: 2, j: 1
// i: 3, j: 1
```

**Labeled `break` in Dart**

Used to exit a specific loop in a nested loop structure.
-   **How it works:**
    1.  Define a **label** before the target loop, ending with a colon (e.g., `outerLoop:`)
    2.  Use `break` followed by that label name (e.g., `break outerLoop;`).
        
-   **Result:** Control exits the **labeled loop**, skipping any remaining iterations.
    
``` dart
outerLoop: // label for the outer loop
for (int i = 1; i <= 3; i++) {
  for (int j = 1; j <= 3; j++) {
    if (j == 2) {
      break outerLoop; // exits both loops
    }
    print('i: $i, j: $j');
  }
}
// Output:
// i: 1, j: 1
```

| Feature | Regular break | Labeled break |
| --- | --- | --- |
| Scope | Innermost loop only | Any labeled outer loop |
| Use Case | Stop one loop | Exit multiple nested loops |
| Syntax Example | `break;` | `break outerLoop;` |
| Label Needed | No | Yes |
| Typical Use | Simple loops | Nested loops |

**In short:**
-   Use `break` for normal loop exits.
-   Use **labeled** `break` to exit **outer loops** directly in nested structures.
    

#### continue and Labeled continue

**What is the `continue` Statement?**

Used to skip the current iteration of a loop and move to the next one.

- Behavior: When executed, all remaining statements in the current iteration are skipped.
- Control Flow: Execution jumps to the start of the loop for the next iteration.
- Scope: Valid only inside loops (for, while, or do-while).

**Regular continue in Loops**
- Scope: Affects the innermost loop where it appears.
- Effect: Skips the rest of the code in the current iteration and proceeds with the next.
- Use Case: Skipping over specific items in a sequence based on a condition (e.g., skip i = 4 or i = 7).
``` dart
for (int i = 1; i <= 7; i++) {
  if (i == 4 || i == 7) {
    continue; // skip printing 4 and 7
  }
  print(i);
}
// Output: 1, 2, 3, 5, 6
```

**Labeled continue in Dart**
Used to control which loop continues in nested loops.
Purpose: Skips the current iteration of an outer loop from inside an inner loop.

**How it works:**
- A label (a valid identifier followed by a colon) is placed before the outer loop.
- Use continue followed by the label name (e.g., `continue outerLoop;`).
- Effect: When executed, control jumps to the next iteration of the labeled loop.
``` dart
outerLoop:
for (int i = 1; i <= 3; i++) {
  for (int j = 1; j <= 3; j++) {
    if (j == 2) {
      continue outerLoop; // skips to next iteration of outer loop
    }
    print('i: $i, j: $j');
  }
}
// Output:
// i: 1, j: 1
// i: 2, j: 1
// i: 3, j: 1
```
| Feature | Regular continue | Labelled continue |
| --- | --- | --- |
| Scope | Innermost loop | Labelled (outer) loop |
| Effect | Skips current iteration | Skips current iteration of outer loop |
| Label Needed | No | Yes |
| Syntax Example | `continue;` | `continue outerLoop;` |
| Use Case | Skip an iteration | Skip outer loop iteration from inner loop |

**In short:**

-   Use `continue` to skip specific iterations in a single loop.
-   Use **labelled** `continue` to skip the current iteration of an **outer loop** in nested structures.
   

## Function
A function is a reusable block of code that performs a specific task.

Input/Output: Accepts input, processes it, and may return output.

**Benefits:**
- Divides large programs into smaller, manageable parts.
- Promotes code reusability.
- Improves readability and maintenance.
  
**Functions as Objects in Dart**

Functions are first-class objects, meaning they can:
- Be stored in variables.
- Be passed as arguments to other functions.
- Be returned from other functions.
``` dart
void greet() => print("Hello!");

void main() {
  var sayHello = greet; // storing function in a variable
  sayHello(); // calling through variable
}
```

| Term | Definition | Example |
| --- | --- | --- |
| Function | Defined outside a class | `int add(int a, int b) => a + b;` |
| Method | Defined inside a class | `class Math { int add(int a, int b) => a + b; }` |


**Structure of a Dart Function**

**1. Function Header**

Return Type: Type of value returned (int, String, void, etc.).

Function Name: Identifier used to call the function.

Parameter List: Inputs passed to the function.

void: Used if the function returns nothing. 

**2. Function Body**
Enclosed in {} - contains executable statements. Ends with a return statement if a value is returned.
``` dart
int add(int a, int b) {
  return a + b;
}

void main() {
  print(add(3, 5)); // Output: 8
}
```

**Function Calling Mechanism (Caller vs. Called)**
- Calling Function: Initiates the call (e.g., main).
- Called Function: The function being invoked (e.g., factorial).

**Execution Flow:**
- The caller calls a function.
- Control transfers to the called function with its parameters.
- The called function executes and returns a result.
 - The caller resumes execution after receiving the return value.
``` dart
int factorial(int n) {
  if (n <= 1) return 1;
  return n * factorial(n - 1);
}

void main() {
  int result = factorial(5);
  print(result); // Output: 120
}
```

| Concept | Description |
| --- | --- |
| Definition | Block of code for a specific task |
| First-Class Object | Can be stored, passed, or returned |
| Return Type | Data type of the output value |
| Parameters | Inputs provided to the function |
| void Keyword | Used for functions without return values |
| Function vs. Method | Outside class vs. Inside class |
| Execution Flow | Caller > Called > Return > Resume |

Positional parameters are assigned by order in the function call and are required unless explicitly made optional. Optional positional parameters are placed inside brackets `[]` and must be nullable or have a default value. Only the right-most positional parameters can be optional. Named parameters, defined inside `{}`, let you pass arguments in any order using `name: value`. Named parameters are optional by default and get `null` if no value is passed unless a default value is assigned. You can force a named parameter to be required using the `required` keyword. Positional parameters must come before named parameters. A function cannot mix **optional positional** parameters with **named** parameters; required positional parameters can be combined with named ones.

**Optional positional parameters**
``` dart
void calculatePositional(int a, [int b = 0]) {
  print(a + b);
}

void main() {
  calculatePositional(5);    // 5
  calculatePositional(5, 3); // 8
}
```

**Named parameters**
``` dart
void calculateNamed({required int c, int d = 1}) {
  print(c + d);
}

void main() {
  calculateNamed(c: 2);       // 3
  calculateNamed(c: 2, d: 10); // 12
}
```

**Required positional plus named parameters**
``` dart
void calculateMixed(int a, {required int c, int d = 1}) {
  print(a + c + d);
}

void main() {
  calculateMixed(5, c: 2); // 8
}
```
**Calling the Function**
When calling the function, you must follow the same strict order:
- Positional Arguments First: You must pass the values for all compulsory positional parameters first, in the correct sequence.
- Named Arguments Second: After all positional values, you can pass the named arguments using the name: value format. The order of the named arguments does not matter.

**Types of Functions**
Dart functions are divided into two main types:
- Predefined Functions (or Library Functions): These are built-in functions provided by the language, like `print()`
- User-Defined Functions: These are functions written and defined by the programmer, such as the `main()` function or any custom logic.

**Categories of Functions**
Functions are also categorized into four types based on their use of parameters (input) and return type (output)  
| Category | Parameter (Input) | Return Type (Output) | Example Use Case |
| --- | --- | --- | --- |
| No Parameter and No Return Type | No | No (void) | Prints a fixed message. |
| With Parameter and No Return Type | Yes | No (void) | Accepts data, processes it, prints result (e.g., cube). |
| No Parameter and With Return Type | No | Yes (e.g., int) | Performs internal calculation and returns value. |
| With Parameter and With Return Type | Yes | Yes (e.g., double) | Takes input, processes it, returns calculated result (e.g., area of a circle). |
  

**Callback function**

A callback function in Dart is a function passed as an argument to another function, which is invoked later when a certain event or operation completes. It enables asynchronous or event-driven programming by allowing one piece of code to execute after another finishes.
A callback is simply a function reference used as a parameter.
``` dart
void main() {
  printData(processData);
}

void printData(void Function(String) callback) {
  String data = "Hello Dart!";
  callback(data);
}

void processData(String data) {
  print("Processed: $data");
}
```

**Why Use Callbacks**
- To execute code after a task completes (e.g., async operations, UI updates).
- To customize the behavior of a function from outside (reusable APIs).
- Common in Flutter widgets, event handlers, and network requests.
``` dart
// Simulated DB query function
Future<void> getUserFromDB(
  Function(Map) onResult,
  Function(String) onError,
) async {
  try {
    await Future.delayed(Duration(seconds: 1)); // simulate DB latency
    Map user = {
      "id": 1,
      "name": "Arnab",
      "role": "user",
    };
    onResult(user); // success callback
  } catch (_) {
    onError("DB read failed"); // error callback
  }
}

void main() {
  print("Querying database...");

  getUserFromDB(
    (data) { // success handler
      print("User fetched: $data");
    },
    (err) { // error handler
      print(err);
    },
  );

  print("DB request sent.");
}
```

**Named callback**
``` dart
void greet() => print("Hello!");

void execute(void Function() callback) => callback();

void main() {
  execute(greet);
}
```
**Anonymous callback**
``` dart
execute(() => print("Hi there!"));
```

**Anonymous (Lambda) Functions**

An anonymous function is a function without a name. It is used for short, self-contained operations, often passed as an argument to another function.
``` dart
(parameterList) {
// function body
};
```
No name or return type is declared.
Parameters appear in parentheses.
Body enclosed in {}.
Ends with a semicolon (;).

**Execution Methods**

_Assign to a variable_
``` dart
void main() {
  var cube = (int n) {
    return n * n * n;
  };

  print(cube(3)); // Output: 27
}
```
The variable `cube` acts as a callable reference.

_Pass as a parameter_
``` dart
void main() {
  var numbers = [1, 2, 3];

  numbers.forEach((n) {
    print(n * n);
  });
}
```
Commonly used with higher-order functions like `.forEach()` or `.map()`.

**Use Cases**
- Compact event handlers or callbacks.
- Inline logic for iteration or filtering.
- Simplifies code where a named function is unnecessary.

**Arrow Function**

The Arrow Function (or Fat Arrow Notation (`=>`)) is a shorthand notation for defining functions in Dart that contain only a single statement or single expression.

_Rules and Syntax_
- Single Expression Only: This notation can only be used when the function body has one expression that can be evaluated. It cannot be used for functions containing multi-statement logic, like if/else or loops.
``` dart
returnType functionName(parameters) => expression;
int add(int a, int b) => a + b; // valid
```
The Notation: The symbol is `=>` (equals sign followed by a greater-than sign).

- No Brackets or return: You remove the curly brackets `{}` and the return keyword. The `=>` operator implicitly returns the expression's result.

**Usage:** It can be applied to both normal functions and anonymous (lambda) functions.

**Recursion**

Recursion is a process where a function calls itself repeatedly. A function that does this is known as a recursive function. Recursion is typically used when a problem can be naturally defined in terms of itself, such as calculating a factorial (e.g., 5! = 4! x 5).
``` dart
int factorial(int n) {
  if (n == 1) return 1; // Base case
  return n * factorial(n - 1); // Recursive call
}

void main() {
  print(factorial(5)); // Output: 120
}
```

| Component | Description |
| --- | --- |
| Recursive Call | The statement inside the function calls itself, usually with a modified input (e.g., `getFactorial(n-1)`). |
| Base Case | An `if` condition that defines the termination point. When met (e.g., `n == 1`), the function returns a simple value and stops the process. |

## Exceptions

An exception is a signal that something went wrong. Dart has two broad families:

| | `Exception` | `Error` |
| --- | --- | --- |
| Meaning | Expected, recoverable failure | Programming bug |
| Examples | `FormatException`, `IOException`, custom exceptions | `TypeError`, `RangeError`, `ArgumentError`, `StateError`, `NoSuchMethodError` |
| Should you catch it? | Yes, if you can handle or report it | Usually no; fix the code instead |
| Base type | Implements `Exception` | Implements `Error` |

`RangeError`, `ArgumentError`, and `StateError` are `Error`s, not `Exception`s, so `on Exception` will **not** catch them.

**`try` / `on` / `catch` / `finally`**
``` dart
class InsufficientBalance implements Exception {
  final double amount;
  const InsufficientBalance(this.amount);

  @override
  String toString() => 'InsufficientBalance: missing $amount';
}

void withdraw(double balance, double amount) {
  if (amount > balance) {
    throw InsufficientBalance(amount - balance);
  }
  print('Withdrew $amount');
}

void main() {
  try {
    withdraw(100, 150);
  } on InsufficientBalance catch (e, stackTrace) {
    print(e); // InsufficientBalance: missing 50.0
    print(stackTrace.toString().split('\n').first);
  } on FormatException {
    print('bad format');
  } catch (e) {
    print('unexpected: $e');
  } finally {
    print('done'); // always runs
  }
}
```

- `on Type` catches only that type and does not bind a variable.
- `on Type catch (e, stackTrace)` binds the exception and its stack trace.
- A bare `catch (e)` catches everything, including `Error`s.
- Put specific `on` clauses before the general `catch`.

**`throw` and `rethrow`**

`throw` accepts any non-null object; use an `Exception` or `Error`. `rethrow` is only valid inside a `catch` block and preserves the original stack trace. `throw e` starts a new trace.
``` dart
void load() {
  try {
    throw const FormatException('bad input');
  } catch (e) {
    print('log: $e');
    rethrow;
  }
}

void main() {
  try {
    load();
  } on FormatException catch (e) {
    print('handled: ${e.message}'); // handled: bad input
  }
}
```

**Stack traces and custom exceptions**

`StackTrace.current` gives the current trace. Override `toString()` on a custom exception so logs are useful. Add fields for the data a handler needs.
``` dart
class ValidationException implements Exception {
  final String field;
  final Object? value;
  const ValidationException(this.field, this.value);

  @override
  String toString() => 'ValidationException($field, value: $value)';
}

Never reject(String field, Object? value) {
  throw ValidationException(field, value);
}

void main() {
  try {
    reject('age', -1);
  } on ValidationException catch (e) {
    print(e); // ValidationException(age, value: -1)
  }
}
```

`finally` runs even when the `try` block returns:
``` dart
int read() {
  try {
    return 1;
  } finally {
    print('cleanup'); // runs before the value is returned
  }
}

void main() {
  print(read()); // cleanup, then 1
}
```

Do not return from `finally`; it silently overrides the value or exception from `try`.

## Type System

Dart is statically and soundly typed. Every expression has a static type, and null safety makes the type system sound. `dynamic` is the escape hatch.

| Type | Meaning | Values | Use |
| --- | --- | --- | --- |
| `Object` | Non-null top type | Every non-null value | A container that accepts anything non-null |
| `Object?` | Top type including null | Every value | Unknown data that still needs checks |
| `dynamic` | Static checking turned off | Every value | JSON, interop, legacy APIs |
| `void` | No usable value | None | Return type for side effects |
| `Never` | Bottom type | No values | Functions that never return normally |
| `Null` | Type of `null` | Only `null` | Rarely written explicitly |

**`Object?` vs `dynamic`**

Both can hold any value, but `Object?` still requires a type check before you use a member. `dynamic` lets any member call compile and checks it at runtime.
``` dart
void main() {
  Object? safe = 'Dart';
  // print(safe.toUpperCase()); // Intentional error: Object? has no toUpperCase.
  if (safe is String) {
    print(safe.toUpperCase()); // DART (promoted)
  }

  dynamic loose = 'Dart';
  print(loose.toUpperCase()); // DART (checked at runtime)
}
```

**Type promotion**

Flow analysis promotes a local variable after an `is` check, a null check, or an `as` cast:
``` dart
void printLength(Object? value) {
  if (value is String) {
    print(value.length); // promoted to String
  } else if (value is List) {
    print(value.length); // promoted to List<dynamic>
  } else {
    print('unsupported');
  }
}

void main() {
  printLength('Dart'); // 4
  printLength([1, 2, 3]); // 3
  printLength(42); // unsupported
}
```

**Why fields often do not promote**

A public field or getter can change between the check and the use, and a subclass can override it. Flow analysis therefore refuses to promote it. Copy it to a local first. Since Dart 3.2, **private final** fields can promote.
``` dart
class Box {
  final String? name;
  Box(this.name);

  int? get length {
    final current = name; // local copy: promotes
    if (current != null) {
      return current.length;
    }
    return null;
  }
}

class Config {
  final String? _name;
  const Config(this._name);

  int? get nameLength {
    if (_name != null) {
      return _name.length; // private final field: promotes in Dart 3.2+
    }
    return null;
  }
}

void main() {
  print(Box('Dart').length); // 4
  print(const Config('Flutter').nameLength); // 7
}
```

For a public field, `name.length` inside the null check is an error; use `name!.length` or a local copy.

**`Never`**

`Never` has no values. A function returning `Never` must throw or loop forever. Because the code after such a call is unreachable, flow analysis can use it for promotion.
``` dart
Never fail(String message) => throw StateError(message);

String describe(int? value) {
  if (value == null) {
    fail('value is required');
  }
  return 'value: $value'; // value is promoted to int
}

void main() {
  print(describe(3)); // value: 3
}
```

**`void`**

`void` means the caller cannot use the returned value. It is not the same as `Never`: a `void` function can return normally.
``` dart
void log(String message) {
  print(message);
}

void main() {
  log('hello');
  // final result = log('hello'); // Intentional error: a void value cannot be used.
}
```

**`is`, `is!`, and `as`**

`is` is a safe runtime check. `as` asserts a type and throws `TypeError` on failure. `runtimeType` is for debugging, not for branching.

## final vs const in Depth

| | `final` | `const` |
| --- | --- | --- |
| Assignment | Once, at runtime | Once, at compile time |
| Where | Local, top-level, static, instance fields | Local, top-level, static, class constants |
| Value | Can be computed while the program runs | Must be a compile-time constant |
| Implies | Not `const` | `final` |
| Collections | Reference is fixed, contents are mutable | Deeply immutable and canonicalized |
| Parameter defaults | Not allowed | Allowed |

**`final` is shallow immutability**

`final` stops reassignment of the variable, not mutation of the object:
``` dart
void main() {
  final list = [1, 2, 3];
  list.add(4); // allowed: final only fixes the reference
  print(list); // [1, 2, 3, 4]

  const frozen = [1, 2, 3];
  // frozen.add(4); // Intentional error: const list is immutable
  print(frozen); // [1, 2, 3]
}
```

**`const` collections are deep and canonicalized**

Every element of a `const` collection must itself be a compile-time constant. Two identical `const` expressions are the **same instance**, so `identical` returns true. Runtime `final` instances are separate objects.
``` dart
void main() {
  const a = [1, 2];
  const b = [1, 2];
  final c = [1, 2];
  final d = [1, 2];

  print(identical(a, b)); // true: canonicalized
  print(identical(c, d)); // false: separate runtime instances
}
```

**Const constructors**

A `const` constructor requires every instance field to be `final`, and its body must be empty apart from initializers.
``` dart
class Point {
  final int x;
  final int y;
  const Point(this.x, this.y);

  @override
  String toString() => 'Point($x, $y)';
}

void main() {
  const p1 = Point(1, 2);
  const p2 = Point(1, 2);
  final p3 = Point(1, 2);

  print(identical(p1, p2)); // true
  print(identical(p1, p3)); // false
  print(p1); // Point(1, 2)
}
```

`const` values can be used where the compiler needs a constant: default parameter values, switch case patterns, annotations, and other `const` expressions. `final` values cannot.

``` dart
void greet({String name = 'guest'}) => print('Hello, $name');

void main() {
  greet(); // Hello, guest
}
```

## Functions in Depth

### Closures and Lexical Scope

A closure is a function that captures variables from the scope where it was created. It captures the **variable**, not a snapshot of its value. Each call to the enclosing function creates a fresh set of captured variables.
``` dart
typedef Counter = int Function();

Counter makeCounter() {
  var count = 0;
  return () => ++count;
}

void main() {
  final a = makeCounter();
  final b = makeCounter();

  print(a()); // 1
  print(a()); // 2
  print(b()); // 1: independent closure
}
```

Lexical scope means names are resolved where the function is written, not where it is called. An inner declaration shadows an outer one:
``` dart
void main() {
  var value = 1;

  void inner() {
    var value = 2; // shadows the outer value
    print(value); // 2
  }

  inner();
  print(value); // 1
}
```

Because the variable itself is captured, later changes are visible:
``` dart
void main() {
  var value = 1;
  final read = () => value;
  value = 42;
  print(read()); // 42
}
```

Dart creates a fresh loop variable for each iteration, so closures made in a `for` loop keep that iteration's value:
``` dart
void main() {
  final callbacks = <int Function()>[];
  for (var i = 0; i < 3; i++) {
    callbacks.add(() => i);
  }
  print(callbacks.map((f) => f()).toList()); // [0, 1, 2]
}
```

### Tear-offs

A tear-off is a reference to a function or method without calling it. Instance method tear-offs keep their receiver.

``` dart
class Greeter {
  final String prefix;
  Greeter(this.prefix);

  void hello(String name) => print('$prefix, $name');
}

void main() {
  final greeter = Greeter('Hello');
  final action = greeter.hello; // instance method tear-off
  action('Dart'); // Hello, Dart

  final lengths = ['a', 'bb', 'ccc'].map((s) => s.length).toList();
  print(lengths); // [1, 2, 3]
}
```

Constructor tear-offs work too:
``` dart
class Point {
  final int x;
  const Point(this.x);

  factory Point.zero() => const Point(0);
}

void main() {
  final makePoint = Point.new; // unnamed constructor tear-off
  final makeZero = Point.zero; // factory constructor tear-off

  print(makePoint(3).x); // 3
  print(makeZero().x); // 0
}
```

Tear-offs are useful for callbacks: `list.forEach(print)`, `items.map(Item.fromJson)`, and `button.onPressed = controller.submit`.

### typedef

A `typedef` gives a name to a function type, making callbacks readable and type-safe. Prefer it over the loose `Function` type.
``` dart
typedef IntOp = int Function(int a, int b);

int add(int a, int b) => a + b;

void main() {
  IntOp op = add; // function tear-off
  print(op(2, 3)); // 5
}
```

Function types can include named or optional parameters:
``` dart
typedef Formatter = String Function(String value, {bool upper});

String format(String value, {bool upper = false}) =>
    upper ? value.toUpperCase() : value;

void main() {
  final Formatter formatter = format;
  print(formatter('dart', upper: true)); // DART

  const Formatter identity = _identity;
  print(identity('dart')); // dart
}

String _identity(String value, {bool upper = false}) => value;
```

Since Dart 2.13, `typedef` can also alias any type, for example `typedef UserId = int;`. Use that sparingly; a plain type is usually clearer.

## Iterable

`Iterable<T>` is the common interface implemented by `List`, `Set`, `Queue`, and generated sequences. Most operations on it are **lazy**: they return a view and do no work until the view is iterated.

**Lazy `map` and `where`**
``` dart
void main() {
  var runs = 0;
  final lazy = [1, 2, 3].map((n) {
    runs++;
    return n * 2;
  });

  print(runs); // 0: nothing has run yet
  print(lazy.toList()); // [2, 4, 6]
  print(runs); // 3
}
```

Terminal operations trigger iteration: `toList`, `toSet`, `forEach`, `reduce`, `fold`, `every`, `any`, `length`, `first`, and `for-in`. A lazy iterable is re-iterable, but the pipeline runs again each time:
``` dart
void main() {
  var runs = 0;
  final lazy = [1, 2].map((n) {
    runs++;
    return n;
  });

  print(lazy.toList()); // [1, 2]
  print(lazy.toList()); // [1, 2]
  print(runs); // 4: the mapper ran twice
}
```

**When `toList()` matters**

A lazy view can see later changes to its source. `toList()` creates a snapshot and gives you index access, `length`, and a reusable `List`.
``` dart
void main() {
  final source = [1, 2, 3];
  final view = source.where((n) => n.isOdd);
  final snapshot = view.toList();

  source.add(5);
  print(view.toList()); // [1, 3, 5]
  print(snapshot); // [1, 3]
}
```

**`expand` flattens one-to-many results**
``` dart
void main() {
  final sentences = ['dart is fun', 'flutter builds ui'];
  final words = sentences.expand((s) => s.split(' ')).toList();
  print(words); // [dart, is, fun, flutter, builds, ui]
}
```

**`firstWhere` with `orElse`**

Without `orElse`, a missing match throws `StateError`.
``` dart
void main() {
  final numbers = [2, 4, 6];
  final found = numbers.firstWhere(
    (n) => n.isOdd,
    orElse: () => -1,
  );
  print(found); // -1

  try {
    print([2, 4].firstWhere((n) => n.isOdd));
  } on StateError {
    print('no match'); // no match
  }
}
```

`whereType<T>()` filters by runtime type:
``` dart
void main() {
  final mixed = <Object>[1, 'a', 2, true];
  print(mixed.whereType<int>().toList()); // [1, 2]
}
```

**Generators: `sync*`, `yield`, `yield*`**

`sync*` defines a lazy synchronous generator. `yield` emits one value at a time; `yield*` delegates to another iterable.
``` dart
Iterable<int> countTo(int max) sync* {
  for (var i = 1; i <= max; i++) {
    yield i;
  }
}

Iterable<int> evensTo(int max) sync* {
  yield* countTo(max).where((n) => n.isEven);
}

void main() {
  print(countTo(4).toList()); // [1, 2, 3, 4]
  print(evensTo(6).toList()); // [2, 4, 6]
}
```

Prefer lazy pipelines for large or short-circuiting work; call `toList()` when you need a concrete snapshot or repeated random access.

## Collections: Choosing the Right One

| Collection | Order | Lookup | Add/remove | Best for |
| --- | --- | --- | --- | --- |
| `List` | Insertion order, index | `list[i]` O(1); `contains` O(n) | End amortized O(1); middle O(n) | Ordered data, duplicates, index access |
| `Set` | Insertion order (`LinkedHashSet`) | `contains` O(1) average | O(1) average | Uniqueness, membership tests |
| `Map` | Insertion order (`LinkedHashMap`) | By key O(1) average | O(1) average | Key-value lookup |
| `Queue` | FIFO | Ends only; `contains` O(n) | Both ends O(1) | BFS, buffers, producer/consumer queues |

For hash collections the bounds are **average**; worst case is O(n) with bad hashes or many collisions. `SplayTreeMap` keeps keys sorted and uses O(log n) operations.

**List, Set, Map, and Queue**
``` dart
import 'dart:collection';

void main() {
  final list = <String>['a', 'b'];
  list.insert(0, 'start'); // O(n): shifts the other elements
  print(list); // [start, a, b]

  final set = <String>{'a', 'b'};
  set.add('a'); // duplicate ignored
  print(set); // {a, b}
  print(set.contains('a')); // true

  final map = <String, int>{'a': 1};
  map['b'] = 2;
  print(map['a']); // 1

  final queue = ListQueue<String>();
  queue.addLast('first');
  queue.addLast('second');
  print(queue.removeFirst()); // first
}
```

**FIFO without O(n) shifts**

`list.removeAt(0)` is O(n) because every remaining element moves. Use a `Queue` for FIFO:
``` dart
import 'dart:collection';

void main() {
  final queue = Queue<int>()..addAll([1, 2, 3]);

  while (queue.isNotEmpty) {
    print(queue.removeFirst()); // 1, then 2, then 3
  }
}
```

**Sorted keys and unordered hashing**
``` dart
import 'dart:collection';

void main() {
  final sorted = SplayTreeMap<String, int>();
  sorted['banana'] = 2;
  sorted['apple'] = 1;
  print(sorted); // {apple: 1, banana: 2}

  final unordered = HashSet<int>()..addAll([3, 1, 2]);
  print(unordered.length); // 3 (order not guaranteed)
}
```

Rules of thumb:
- Need index or duplicates: `List`.
- Need uniqueness or fast membership: `Set`.
- Need key-value lookup: `Map`.
- Need FIFO/BFS: `Queue`.
- Need sorted keys: `SplayTreeMap`.
- Do not care about order: `HashSet` / `HashMap`.

## Strings

A Dart `String` is immutable and stores a sequence of **UTF-16 code units**. `length` counts code units, not visible characters.

- `codeUnits` gives UTF-16 units.
- `runes` gives Unicode **code points**.
- A **grapheme cluster** is one user-perceived character and may contain several code points (for example, an emoji family joined with zero-width joiners). In Flutter, use the `characters` package (`package:characters/characters.dart`) for grapheme clusters.

``` dart
void main() {
  const wave = '👋';
  print(wave.length); // 2 code units
  print(wave.runes.length); // 1 code point
  print(wave.runes.first.toRadixString(16)); // 1f44b

  const family = '👨‍👩‍👧';
  print(family.length); // 8 code units
  print(family.runes.length); // 5 code points (3 people + 2 joiners)

  const mixed = 'A👋B';
  print(mixed.length); // 4
  print(mixed.runes.length); // 3
}
```

Build strings from code points with `String.fromCharCodes`:
``` dart
void main() {
  final wave = String.fromCharCodes([0x1F44B]);
  print(wave); // 👋
  print(wave.runes.length); // 1
}
```

**`StringBuffer`**

`+` creates a new string on every iteration, which is O(n²) for a long loop. `StringBuffer` appends to a growable buffer and produces the final string once, O(n) amortized.
``` dart
void main() {
  final buffer = StringBuffer();
  for (var i = 0; i < 3; i++) {
    buffer.write('Item $i ');
  }
  print(buffer.toString().trim()); // Item 0 Item 1 Item 2

  final joined = StringBuffer()..writeAll(['a', 'b', 'c'], '-');
  print(joined); // a-b-c
}
```

Use raw strings (`r'...'`) for regexes and Windows paths, and `int.tryParse` / `double.tryParse` when input may be invalid.

## Libraries

Every Dart file is a library unless it is a `part` of another library. The `import` and `export` directives control which names are visible.

- `show` includes only the listed names.
- `hide` excludes the listed names.
- `as` gives a prefix, which also resolves name clashes.
- `deferred as` loads a library on demand on the web.
- `export` re-exports names so consumers of your library see them.
- A name starting with `_` is private to its library, not to its class.
- `part` / `part of` split one library across files.

``` dart
import 'dart:convert' as convert;
import 'dart:math' show max;

void main() {
  print(max(3, 7)); // 7
  print(convert.jsonEncode({'a': 1})); // {"a":1}
}
```

A re-exporting library looks like this (no `main` needed):
``` dart
export 'dart:math' show max;
```

Deferred loading is web-only: `import 'package:heavy/heavy.dart' deferred as heavy;` downloads the library when `heavy.loadLibrary()` completes. On the VM it behaves like a normal import.

**Privacy**

`_counter` is visible anywhere in the same library, including its `part` files, but not from another file. If two files must share private names, make one a `part` of the other. Prefer separate libraries and public APIs when possible.

**pubspec version constraints**

| Constraint | Meaning |
| --- | --- |
| `^1.2.3` | `>=1.2.3 <2.0.0` |
| `^0.2.3` | `>=0.2.3 <0.3.0` (caret treats `0.x` specially) |
| `>=1.2.3 <1.5.0` | Explicit range |
| `1.2.3` | Exactly that version |
| `any` | Any version; avoid it in applications |

`pubspec.lock` pins the resolved versions of an application and should be committed. `dart pub get` respects the lockfile; `dart pub upgrade` resolves newer versions inside the constraints. Use `dependency_overrides` only temporarily while debugging.

## Memory

Dart objects live on the heap. A variable holds a **reference** to an object, and assignment copies that reference, not the object.
``` dart
void main() {
  final a = [1, 2];
  final b = a; // same object
  b.add(3);
  print(a); // [1, 2, 3]
  print(identical(a, b)); // true
}
```

**Arguments are passed by value**

The reference is copied into the parameter. Mutating the object is visible to the caller; reassigning the parameter is not.
``` dart
class Box {
  int value;
  Box(this.value);
}

void mutate(Box box) => box.value = 99;

void reassign(Box box) {
  box = Box(0); // only the local parameter changes
}

void main() {
  final box = Box(1);

  mutate(box);
  print(box.value); // 99

  reassign(box);
  print(box.value); // 99
}
```

**Garbage collection**

- Dart uses a generational, mark-sweep garbage collector. New objects start in the young generation; survivors are promoted to the old generation.
- Cycles are collected; you do not need to break them manually.
- Dart code cannot force a collection. The VM decides when to run.
- `dispose()`, `close()`, and `cancel()` release non-memory resources such as controllers, streams, timers, and native handles. They are not garbage collection.

Common leaks in Flutter: unremoved listeners, undisposed controllers, timers that outlive a widget, global caches, and closures stored in long-lived objects that capture large widget state.

`identical(a, b)` checks object identity; `a == b` checks value equality (which defaults to identity unless overridden).

## JSON Encode and Decode

`jsonEncode` and `jsonDecode` live in `dart:convert`.

- Encodable values: `null`, `bool`, `num`, `String`, `List`, and `Map` with string keys.
- `jsonEncode` throws `JsonUnsupportedObjectError` for objects it does not understand, unless you pass `toEncodable`.
- `jsonDecode` returns `dynamic`: the top level may be `Map<String, dynamic>`, `List<dynamic>`, `String`, `num`, `bool`, or `null`.
- `jsonDecode` throws `FormatException` for malformed input.
- Validate shapes with `is` checks instead of long `as` chains; `as` throws `TypeError`.

**Decode into a typed model**
``` dart
import 'dart:convert';

class User {
  final int id;
  final String name;

  const User({required this.id, required this.name});

  factory User.fromJson(Map<String, dynamic> json) {
    final id = json['id'];
    final name = json['name'];
    if (id is! int || name is! String) {
      throw const FormatException('Invalid user JSON');
    }
    return User(id: id, name: name);
  }
}

void main() {
  final raw = '{"id": 7, "name": "Arnab"}';
  final decoded = jsonDecode(raw);

  if (decoded is Map<String, dynamic>) {
    final user = User.fromJson(decoded);
    print(user.name); // Arnab
  }

  final list = jsonDecode('[1, 2, 3]');
  if (list is List) {
    print(list.whereType<int>().toList()); // [1, 2, 3]
  }

  print(jsonEncode({'ok': true, 'items': [1, 2]}));
  // {"ok":true,"items":[1,2]}
}
```

**Read numbers safely**

JSON numbers can arrive as `int`, `double`, or (from some APIs) `String`. Normalize at the boundary.
``` dart
int readInt(Object? value) {
  if (value is int) return value;
  if (value is num) return value.toInt();
  if (value is String) {
    final parsed = int.tryParse(value);
    if (parsed != null) return parsed;
  }
  throw FormatException('Not an int: $value');
}

void main() {
  print(readInt(3)); // 3
  print(readInt(3.9)); // 3
  print(readInt('42')); // 42
}
```

**Handle malformed JSON**
``` dart
import 'dart:convert';

void main() {
  try {
    jsonDecode('{bad json');
  } on FormatException catch (e) {
    print('invalid JSON: ${e.message}');
  }
}
```

**Encode a custom object**

Provide `toEncodable` for types that are not directly encodable:
``` dart
import 'dart:convert';

class User {
  final String name;
  const User(this.name);

  Map<String, dynamic> toJson() => {'name': name};
}

void main() {
  const user = User('Arnab');
  final encoded = jsonEncode(user, toEncodable: (object) {
    if (object is User) return object.toJson();
    return object.toString();
  });
  print(encoded); // {"name":"Arnab"}
}
```

A decoded `Map<String, dynamic>` is a boundary type. Parse it into a typed model once, then keep `dynamic` out of the rest of the application.

## Beyond Core Dart

Records, patterns, generics, and equality are covered in the companion repository:

- [dart_oop](https://github.com/anjumArnab/dart_oop)

There you will find:

- **Records**: `(int, String)`, named fields, and destructuring.
- **Patterns**: object, list, and map patterns, `if-case`, and switch destructuring.
- **Generics**: bounded type parameters, generic classes and functions, and variance.
- **Equality**: `==`, `hashCode`, `identical`, `Object.hash`, and `Equatable`.

## 30 Interview Questions

1. **What is the difference between `var`, `final`, `const`, and `dynamic`?**
   `var` infers a type; `final` allows one runtime assignment; `const` is a compile-time constant; `dynamic` disables static checking.

2. **Does `var` make a variable nullable?**
   No. `var name = 'A';` is a non-nullable `String`. Only `?` or `dynamic` allows null.

3. **What does `dynamic` actually do?**
   It turns off static type checking for that expression, so member calls compile and are resolved at runtime.

4. **When did sound null safety ship?**
   Dart 2.12, in March 2021.

5. **`final` vs `const` for collections?**
   `final` fixes only the reference; the contents can change. `const` is a deeply immutable compile-time constant, and identical const expressions are canonicalized to one instance.

6. **`Object` vs `Object?` vs `dynamic` vs `Never` vs `void`?**
   `Object` is the non-null top type; `Object?` includes null; `dynamic` disables checking; `Never` has no values (never returns); `void` means the value cannot be used.

7. **Why do public fields often fail to promote, and how do you fix it?**
   A field or getter can change or be overridden, so flow analysis does not promote it. Copy it to a local (`final v = field;`) and check that. Private final fields promote since Dart 3.2.

8. **`Exception` vs `Error`?**
   `Exception` is for expected, recoverable failures; `Error` signals a programming bug. Catch exceptions, usually not errors.

9. **`on` vs `catch` vs `finally`?**
   `on Type` catches only that type; `catch (e, st)` catches everything and binds the stack trace; `finally` always runs.

10. **What does `rethrow` do?**
    It rethrows the current exception while preserving its original stack trace. `throw e` starts a new trace.

11. **How do you write a custom exception?**
    Implement `Exception`, add useful fields, and override `toString()`.

12. **Dart 3 switch: is fall-through allowed? Is `break` required?**
    No implicit fall-through; each non-empty case stops on its own. `break` is optional and only exits early.

13. **What must a switch expression satisfy?**
    It must be exhaustive, with comma-separated `pattern => expression` arms and no `break`.

14. **How do you choose between `List`, `Set`, `Map`, and `Queue`?**
    List for order and index access; Set for uniqueness; Map for key-value lookup; Queue for FIFO/BFS.

15. **What is the default `Set` implementation?**
    `LinkedHashSet`, which keeps insertion order and gives average O(1) add/contains/remove.

16. **What is the default `Map` implementation?**
    `LinkedHashMap`, which keeps insertion order and gives average O(1) lookup/insert/remove.

17. **Why is `list.removeAt(0)` slow?**
    It shifts every remaining element, O(n). Use `Queue.removeFirst()` for O(1) FIFO.

18. **When do `map` and `where` run?**
    Not until the result is iterated. They return lazy views; `toList`, `for-in`, `length`, and `reduce` trigger the work.

19. **When does `toList()` matter?**
    When you need a materialized snapshot, index/length access, reuse without re-running the pipeline, or an API that requires a `List`.

20. **What does `firstWhere` do without `orElse`?**
    It throws `StateError` when nothing matches. Pass `orElse` to return a fallback.

21. **What are `sync*`, `yield`, and `yield*`?**
    `sync*` defines a lazy synchronous generator; `yield` emits one value; `yield*` delegates to another iterable.

22. **`expand` vs `map`?**
    `map` is one-to-one; `expand` is one-to-many and flattens the returned iterables.

23. **Why is `String.length` not the number of visible characters?**
    Strings are UTF-16 code units. Emoji and joined sequences can use several code units; use `runes` for code points and the `characters` package for grapheme clusters.

24. **Why use `StringBuffer`?**
    Repeated `+` creates a new string each time (O(n²)); `StringBuffer` appends in amortized O(n).

25. **How are arguments passed in Dart?**
    By value: the reference is copied. Mutating the object is visible to the caller; reassigning the parameter is not.

26. **How does Dart's garbage collector work, and can you force it?**
    It is a generational mark-sweep collector that runs automatically and collects cycles. Dart code cannot force a collection. `dispose()` releases non-memory resources.

27. **How do you decode JSON safely?**
    `jsonDecode` returns `dynamic`; check `is Map<String, dynamic>` or `is List`, validate each field with `is` or `tryParse`, and throw `FormatException` for bad shapes.

28. **What is a closure and what does it capture?**
    A function plus the lexical environment where it was created. It captures variables (not copies) and each enclosing call creates a fresh environment.

29. **What is a tear-off and what is a `typedef`?**
    A tear-off is a reference to a function or method without calling it. A `typedef` names a function type so callbacks are readable and type-safe.

30. **How do imports and pubspec constraints work?**
    `show`/`hide` filter names, `as` prefixes, `deferred` loads on demand on the web, `export` re-exports, and `_` is library-private. `^1.2.3` means `>=1.2.3 <2.0.0`.

## 10 Predict-the-Output Puzzles

**1. Reference aliasing**
``` dart
void main() {
  final a = [1, 2];
  final b = a;
  b.add(3);
  print(a);
}
```
<details><summary>Answer</summary>

`[1, 2, 3]`. `a` and `b` reference the same list, and `final` does not freeze the contents.
</details>

**2. Const identity**
``` dart
void main() {
  const a = [1, 2];
  const b = [1, 2];
  final c = [1, 2];
  print(identical(a, b));
  print(identical(a, c));
}
```
<details><summary>Answer</summary>

`true`, then `false`. The two `const` lists are canonicalized to one instance; the `final` list is a separate runtime object.
</details>

**3. Lazy mapping**
``` dart
void main() {
  var runs = 0;
  final result = [1, 2, 3].map((n) {
    runs++;
    return n * 2;
  });

  print(runs);
  print(result.toList());
  print(runs);
}
```
<details><summary>Answer</summary>

`0`, `[2, 4, 6]`, `3`. `map` is lazy; the mapper runs only when `toList()` iterates.
</details>

**4. Independent closures**
``` dart
typedef Counter = int Function();

Counter makeCounter() {
  var count = 0;
  return () => ++count;
}

void main() {
  final a = makeCounter();
  final b = makeCounter();
  print(a());
  print(a());
  print(b());
}
```
<details><summary>Answer</summary>

`1`, `2`, `1`. Each call to `makeCounter` creates a separate captured `count`.
</details>

**5. String units**
``` dart
void main() {
  const text = '👋';
  print(text.length);
  print(text.runes.length);
  print(text.runes.first == 0x1F44B);
}
```
<details><summary>Answer</summary>

`2`, `1`, `true`. The emoji uses two UTF-16 code units but is one Unicode code point.
</details>

**6. For-in assignment**
``` dart
void main() {
  final nums = [1, 2, 3];
  for (var n in nums) {
    n *= 2;
    print(n);
  }
  print(nums);
}
```
<details><summary>Answer</summary>

`2`, `4`, `6`, then `[1, 2, 3]`. The loop variable is a copy; the list is unchanged.
</details>

**7. Parameter reassignment**
``` dart
class Box {
  int value;
  Box(this.value);
}

void change(Box box) => box = Box(0);
void mutate(Box box) => box.value = 9;

void main() {
  final box = Box(1);
  change(box);
  print(box.value);
  mutate(box);
  print(box.value);
}
```
<details><summary>Answer</summary>

`1`, then `9`. `change` reassigns only its local parameter; `mutate` changes the shared object.
</details>

**8. Switch expression**
``` dart
String label(int n) => switch (n) {
      < 0 => 'neg',
      0 => 'zero',
      _ => 'pos',
    };

void main() {
  print([label(-1), label(0), label(1)]);
}
```
<details><summary>Answer</summary>

`[neg, zero, pos]`. The wildcard `_` makes the switch exhaustive.
</details>

**9. Finally and return**
``` dart
int run() {
  try {
    return 1;
  } finally {
    print('finally');
  }
}

void main() => print(run());
```
<details><summary>Answer</summary>

`finally`, then `1`. `finally` runs before the value is returned.
</details>

**10. Null-aware cascade**
``` dart
class Counter {
  int value = 0;
  void inc() => value++;
}

void tryInc(Counter? counter) {
  counter?..inc();
}

Counter? maybeCounter() => null;

void main() {
  Counter? c = maybeCounter();
  tryInc(c);
  print(c?.value);
  c = Counter();
  c.inc();
  c.inc();
  print(c.value);
}
```
<details><summary>Answer</summary>

`null`, then `2`. `?..` skips the entire cascade when the receiver is null.
</details>

## One-Page Cheat Sheet

**Variables and null safety**
- `var x = 1;` infers `int`; `var x;` is `dynamic`.
- `final` = one runtime assignment; `const` = compile-time constant, canonicalized.
- `String?` is nullable; `String` is not. `?..`, `?.`, `??`, `??=`, `!`, and `late` handle null and deferred initialization.
- `late` is lazy and throws `LateInitializationError` if read before assignment.

**Types**
- `Object` (non-null top), `Object?` (includes null), `dynamic` (no static checks), `void` (unusable value), `Never` (never returns).
- Promotion works for locals and private final fields; copy public fields to a local.
- `is` is safe; `as` throws `TypeError`; `runtimeType` is for debugging.

**Functions**
- Positional, optional positional `[]`, or named `{}` (not both optional forms together).
- `required` marks a named parameter mandatory.
- Closures capture variables; tear-offs reference methods without calling; `typedef` names a function type.
- `=>` is shorthand for a single expression.

**Collections**
| Need | Use | Key cost |
| --- | --- | --- |
| Order, index, duplicates | `List` | index O(1), contains O(n) |
| Uniqueness, membership | `Set` | average O(1) |
| Key-value lookup | `Map` | average O(1) |
| FIFO / BFS | `Queue` | ends O(1) |
| Sorted keys | `SplayTreeMap` | O(log n) |

**Iterables**
- `map`, `where`, and `expand` are lazy; `toList`, `for-in`, `reduce`, and `length` run them.
- `firstWhere` needs `orElse` unless a miss should throw `StateError`.
- `sync*` + `yield` builds a lazy iterable; `yield*` delegates.

**Strings**
- UTF-16 code units: `length`, `codeUnits`.
- Code points: `runes`.
- Grapheme clusters: `characters` package.
- `StringBuffer` for loops; `+` in a loop is O(n²).

**Exceptions**
- `Exception` = expected failure; `Error` = bug.
- `try` / `on Type catch (e, st)` / `catch` / `finally`.
- `rethrow` preserves the stack trace; `throw` starts a new one.
- Custom exception: `implements Exception`, override `toString()`.

**Switch (Dart 3)**
- No implicit fall-through; `break` optional.
- Switch expression: `switch (x) { pattern => value, ... }`, must be exhaustive.
- Use `_` as the wildcard for open types.

**Libraries and packages**
- `show`, `hide`, `as`, `deferred as`, `export`; `_` is library-private.
- `^1.2.3` = `>=1.2.3 <2.0.0`; commit `pubspec.lock` for apps.

**JSON**
- `jsonEncode` / `jsonDecode` from `dart:convert`.
- Decode returns `dynamic`; validate with `is` and `tryParse`.
- Parse into typed models at the boundary; `as` throws `TypeError`.

**Memory**
- Variables hold references; arguments pass the reference by value.
- Mutating an object is shared; reassigning a parameter is local.
- GC is automatic and generational; `dispose()` releases controllers, listeners, and native resources.

**Records, patterns, generics, equality**
- See [dart_oop](https://github.com/anjumArnab/dart_oop).
