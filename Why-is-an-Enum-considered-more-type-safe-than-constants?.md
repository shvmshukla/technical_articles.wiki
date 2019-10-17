[Why is an Enum considered more type-safe than constants?](https://stackoverflow.com/questions/3972704/why-is-an-enum-considered-more-type-safe-than-constants)

**Answer-**
Imagine these two method signatures:

_**void rawF(char someFlag)**_;

_**void enumF(MyFlags someFlag);**_

The latter is more restrictive as only the valid values of MyFlags are allowed. In the former case, any character could be passed - even if only the values defined in "constants" where used.

Happy coding.

