# __PROJECT “my_string” REQUIREMENTS__

###### __*Note 0: The letters next to the requirements’ ID’s (“M”, ”S”, ”C”, ”W”) denote “must have”, “should have”, “could have” and “won’t have this time”.*__

###### __*Note 1: These requirements contain only the bare-bones features of the project as that will be the focus of the implementation.*__

> ### __D_0.0 - Functional Requirements (FR):__

> #### __*D_0.0_HF_0.1.0 - FR’s Related to Header Files:*__

>> 1. __D_0.0_HF_0.1.1 - M -__ The “my_string.h” header file shall contain the declaration of type “my_string” which is an abstract class utilized to declare the two string types “my_mutable_string” and “my_immutable_string”.	
>> 1. __D_0.0_HF_0.1.2 - M -__ The ”my_mutable_string.h” and “my_immutable_string.h” header files shall contain the declarations of types “my_mutable_string” and “my_immutable_string” which are classes designed to provide the user with the capability to use mutable and immutable strings in their codebase.	
>> 1. __D_0.0_HF_0.1.3 - M -__ The “my_printable.h” header file shall contain the declaration of the interface “my_printable” which is to be implemented by the base type “my_string”, allowing the types “my_mutable_string” and “my_immutable_string” to print themselves through the object “std::cout” onto the command prompt.	
>> 1. __D_0.0_HF_0.1.4 - M -__ The “my_string.h”, ”my_mutable_string.h”, “my_immutable_string.h” and the “my_printable.h” header files shall contain include guards for the compiler to help the user’s codebase avoid double inclusion.	
>> 2. __D_0.0_HF_0.1.5 - M -__ The “my_mutable_string.h” and “my_immutable_string.h” header files shall enable the users to utilize the types “my_mutable_string” and “my_immutable_string” in their codebase. These classes will provide comprehensive string handling functionalities akin to that of “std::string” as listed below:
>>     1. __D_0.0_HF_0.1.5.1__ - Construction and Destruction: Enable users to create and destroy “my_mutable_string” and “my_immutable_string” objects.
>>     1. __D_0.0_HF_0.1.5.2__ - Assignment and Copy: Facilitate assignment and copy operations for “my_mutable_string” and “my_immutable_string” objects.
>>     1. __D_0.0_HF_0.1.5.3__ - Element Access: Provide methods to access specific elements, as well as front and back elements of the “my_mutable_string” and “my_immutable_string” objects.
>>     1. __D_0.0_HF_0.1.5.4__ - C-Style String Conversion: Allow conversion to a C-style string from “my_mutable_string” (as “char*”) and “my_immutable_string” (as “const char*”) objects.
>>     1. __D_0.0_HF_0.1.5.5__ - Iterators: Offer iterators to navigate from the beginning to the end of the “my_mutable_string” and “my_immutable_string” objects.
>>     1. __D_0.0_HF_0.1.5.6__ - Utility Methods: Include functions to check if the “my_mutable_string” and “my_immutable_string” are empty, determine the length of the “my_mutable_string” and “my_immutable_string” and clear the  “my_mutable_string” and “my_immutable_string”.
>>     1. __D_0.0_HF_0.1.5.7__ - Modification Methods: Enable inserting, appending (pushing a character to the back), and removing (popping a character from the back) operations on the “my_mutable_string” and “my_immutable_string” objects.
>>     1. __D_0.0_HF_0.1.5.8__ - String Manipulation: Provide capabilities to replace a portion of the  “my_mutable_string” and “my_immutable_string”, swap contents between “my_mutable_string”, “my_immutable_string” and other strings, find substrings and erase parts of or the entire  “my_mutable_string” and “my_immutable_string” objects.
>>     1. __D_0.0_HF_0.1.5.9__ - Comparison Functions: Allow for the comparison of two  “my_mutable_string” and “my_immutable_string” objects or with other strings.
>>     1. __D_0.0_HF_0.1.5.10__ - Substring Functionality: Enable returning a substring from the  “my_mutable_string” and “my_immutable_string” objects.
>> 1. __D_0.0_HF_0.1.6 - S -__ All header files shall define any necessary related constants or enumerated types used across the library, such as default sizes, error codes, or mode flags.
>> 1. __D_0.0_HF_0.1.7 - S -__ If global utility functions (like string conversion utilities or global comparison operators) are used, their prototypes should be declared in an appropriate header file.

> #### __*D_0.0_SC_0.2 - FR’s Related to Source Files:*__

>> 1. __D_0.0_SC_0.2.1 - M -__ The ”my_mutable_string.cpp”, “my_immutable_string.cpp” and the “my_printable.cpp” source files shall contain the definitions of the declarations that reside in the “my_mutable_string.h”, “my_immutable_string.h” and “my_printable.h” header files.
>> 1. __D_0.0_SC_0.2.2 - M -__ The ”my_mutable_string.cpp”, “my_immutable_string.cpp” and the “my_printable.cpp” source files shall contain include guards to let the compiler help prevent double inclusion in the user’s codebase.
>> 1. __D_0.0_SC_0.2.3 - M -__ The ”my_mutable_string.cpp”, “my_immutable_string.cpp” and the “my_printable.cpp” source files shall include their proper header files in order to define the related declarations.
>> 1. __D_0.0_SC_0.2.4 - M -__ The ”my_mutable_string.cpp” source file shall be implemented in an old C-style way where the class has to manage the memory on its own whereas “my_immutable_string.cpp” shall be implemented features introduced in the C++11 standard.
>> 1. __D_0.0_SC_0.2.5 - M -__ Memory operations inside the source files ”my_mutable_string.cpp” and the “my_immutable_string.cpp” shall be performed safely to prevent leaks and dangling pointers.
>> 1. __D_0.0_SC_0.2.6 - S -__ Performance-critical functions within the source files shall be identified, and optimization techniques (like efficient memory management and algorithm optimization) shall be applied.
>> 1. __D_0.0_SC_0.2.7 - S -__ All source files shall consistently implement error handling as per the project's error handling strategy, ensuring exceptions are thrown and caught as specified in the requirements.
>> 1. __D_0.0_SC_0.2.8 - C -__ Each source file shall include comments explaining the purpose of the code, function definitions, complex logic, and any assumptions or dependencies.
>> 1. __D_0.0_SC_0.2.9 - C -__ Naming conventions for variables, functions, classes, and other code elements within the source files shall be consistent throught all other files in the project.

> #### __*ER_0.3 - FR’s Related to Error Handling:*__

>> 1. __D_0.0_ER_0.3.1 - S -__ The library shall throw a “std::bad_alloc” exception if memory allocation for string operations (like construction, concatenation, or resizing) fails.
>> 1. __D_0.0_ER_0.3.2 - S -__ Any method that accesses string characters by index (such as “at(index)” or “operator[]”) shall throw “std::out_of_range” if the index is beyond the string's current length.
>> 1. __D_0.0_ER_0.3.3 - S -__ Methods that require a valid C-style string (e.g., constructor taking “const char*”) shall throw “std::invalid_argument” when passed a null pointer.
>> 1. __D_0.0_ER_0.3.4 - S -__  If the string operation results in a string length exceeding a predefined maximum limit, the library shall throw a “std::length_error” exception.
>> 1. __D_0.0_ER_0.3.5 - S -__ Any attempt to modify an instance of my_immutable_string (like appending or altering characters) shall result in a “std::logic_error” exception.
>> 1. __D_0.0_ER_0.3.6 - S -__  For other general errors not covered by specific exceptions, the library shall use std::runtime_error with a clear error message describing the issue.

> ### __D_1.0 - Non-Functional Requirements (NFR):__

>> 1. __D_1.0_NFR_1.1 - M -__ The library should ensure efficient memory usage, avoiding unnecessary memory allocation.
>> 1. __D_1.0_NFR_1.2 - S -__ String operations should be optimized for speed, especially common operations like concatenation, comparison, and length calculation.
>> 1. __D_1.0_NFR_1.3 - C -__ The library should handle errors gracefully and provide consistent results. S
>> 1. __D_1.0_NFR_1.4 - M -__ The library should be robust against common issues like memory leaks and buffer overflows.
>> 1. __D_1.0_NFR_1.5 - C -__ The API should be clear and intuitive, making it easy for users to understand and implement.
>> 1. __D_1.0_NFR_1.6 - W -__ The documentation should be comprehensive, including examples of key functionalities.
>> 1. __D_1.0_NFR_1.7 - C -__ Code should be well-organized, modular, and easy to modify or extend.
>> 1. __D_1.0_NFR_1.8 - C -__ The library should follow coding standards and best practices for readability and maintainability.
>> 1. __D_1.0_NFR_1.9 - S -__ The library should be compatible with multiple platforms and compilers, ensuring it works on different systems without modification.
>> 1. __D_1.0_NFR_1.10 - C -__ The design should be scalable, allowing for future enhancements or additions without significant restructuring.
>> 1. __D_1.0_NFR_1.11 - M -__ The library should be secure from vulnerabilities, especially in functions that handle external input or manipulate memory.
>> 1. __D_1.0_NFR_1.12 - S -__ The code should be written in a way that makes it easy to test, with clear separation of concerns and isolation of functionalities.
>> 1. __D_1.0_NFR_1.13 - M -__ The library should adhere to the C++ standard (C++11) and be mindful of not using deprecated features.
>> 1. __D_1.0_NFR_1.14 - M -__ The library should integrate well with existing C++ libraries and frameworks.
>> 1. __D_1.0_NFR_1.15 - M -__ The library should avoid unnecessary computations and optimize for minimal CPU usage during string operations.

> ### __D_2.0 - Constraints (C):__

>> 1. __D_2.0_C_2.1 - M -__ The library shall be implemented exclusively in C++ (specifically C++11) without relying on external libraries or frameworks beyond the C++ Standard Library.
>> 1. __D_2.0_C_2.2 - S -__ The library should be compatible with major operating systems like Windows, Linux, and macOS.
>> 1. __D_2.0_C_2.3 - S -__ The library should be compatible with standard C++ compilers, such as GCC, Clang, and MSVC.
>> 1. __D_2.0_C_2.4 - C -__ Memory overhead for string storage should not significantly exceed the size of the string data.
>> 1. __D_2.0_C_2.5 - S -__ Performance-critical operations should have a time complexity no worse than O(n) for average use cases.
>> 1. __D_2.0_C_2.7 - M -__ Given the solo nature of the project, development time may be limited, impacting the scope of features and optimizations.
>> 1. __D_2.0_C_2.8 - C -__ Testing on multiple platforms or compilers may be limited by the availability of resources or access to different environments.
>> 1. __D_2.0_C_2.9 - M -__ The library's design shall adhere to object-oriented principles and C++ best practices.
>> 1. __D_2.0_C_2.10 - M -__ The library shall not include features that significantly deviate from its primary purpose as a string handling utility.
>> 1. __D_2.0_C_2.11 - M -__ Any code used from external sources must comply with open-source licensing, and the library itself will be distributed under an appropriate open-source license.
>> 1. __D_2.0_C_2.12 - M -__ Due to the solo nature of the project, large-scale scalability features may be limited in scope.
>> 1. __D_2.0_C_2.13 - M -__ Documentation might be limited to essential information, given the project's limited nature and time constraints.