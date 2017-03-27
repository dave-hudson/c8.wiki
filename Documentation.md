# Documentation #

c8 is an arbitrary precision arithmetic library written in C++.  It provides 3 public classes, `c8::natural`, `c8::integer`, and `c8::rational`.  These types represent natural numbers (0 and positive integers), integers, and rational numbers respectively.

Aside from constructors and destructors, the general approach within the library is to support standard C++ operators.  Each class has additional methods where they make sense, however.

## c8::natural ##

### `natural()` ###

Constructs a natural number with a value of zero.

### `natural(unsigned long long v)` ###

Constructs a natural number with a value of `v`.

### `natural(const std::string &v)` ###

Constructs a natural number by parsing the string `v`.  `v` may have a prefix of "0" for an octal value, or "0x" for a hexadecimal value.

### `natural(const natural &v)` ###

Copy constructor.  The new natural number will have the same value as `v`.

### `natural(natural &&v)` ###

Move constructor.  New natural number will have the contents of `v`, and `v` will be left as zero.

### `~natural()` ###

Destructor.

### `auto operator =(const natural &v) -> natural &` ###

Copy assignment operator.  Target natural number becomes equal to `v`.

### `auto operator =(const natural &&v) noexcept -> natural &` ###

Move assignment operator.  Target natural number takes all of the characteristics of `v`, and `v` is left as zero.

### `auto count_bits() const noexcept -> unsigned int` ###

TBD

### `auto compare(const natural &v) const noexcept -> comparison` ###

TBD

### `auto operator +(natural_digit v) const -> natural` ###

TBD

### `auto operator +(const natural &v) const -> natural` ###

TBD

### `auto operator +=(natural_digit v) -> natural &` ###

TBD

### `auto operator +=(const natural &v) -> natural &` ###

TBD

### `auto operator -(natural_digit v) const -> natural` ###

TBD

### `auto operator -(const natural &v) const -> natural` ###

TBD

### `auto operator -=(natural_digit v) -> natural &` ###

TBD

### `auto operator -=(const natural &v) -> natural &` ###

TBD

### `auto operator <<(unsigned int count) const -> natural` ###

TBD

### `auto operator <<=(unsigned int count) -> natural &` ###

TBD

### `auto operator >>(unsigned int count) const -> natural` ###

TBD

### `auto operator >>=(unsigned int count) -> natural &` ###

TBD

### `auto operator *(natural_digit v) const -> natural` ###

TBD

### `auto operator *(const natural &v) const -> natural` ###

TBD

### `auto operator *=(natural_digit v) -> natural &` ###

TBD

### `auto operator *=(const natural &v) -> natural &` ###

TBD

### `auto operator /(natural_digit v) const -> natural` ###

TBD

### `auto operator /(const natural &v) const -> natural` ###

TBD

### `auto operator /=(natural_digit v) -> natural &` ###

TBD

### `auto operator /=(const natural &v) -> natural &` ###

TBD

### `auto operator %(natural_digit v) const -> natural_digit` ###

TBD

### `auto operator %(const natural &v) const -> natural` ###

TBD

### `auto operator %=(natural_digit v) -> natural &` ###

TBD

### `auto operator %=(const natural &v) -> natural &` ###

TBD

### `auto divide_modulus(natural_digit v) const -> std::pair<natural, natural_digit>` ###

TBD

### `auto divide_modulus(const natural &v) const -> std::pair<natural, natural>` ###

TBD

### `auto gcd(const natural &v) const -> natural` ###

TBD

### `auto to_unsigned_long_long() const -> unsigned long long` ###

TBD

### `friend auto operator <<(std::ostream &outstr, const natural &v) -> std::ostream &` ###

TBD

### `auto is_zero() const noexcept -> bool` ###

TBD

### `auto operator ==(const natural &v) const -> bool` ###

TBD

### `auto operator !=(const natural &v) const -> bool` ###

TBD

### `auto operator >(const natural &v) const -> bool` ###

TBD

### `auto operator >=(const natural &v) const -> bool` ###

TBD

### `auto operator <(const natural &v) const -> bool` ###

TBD

### `auto operator <=(const natural &v) const -> bool` ###

TBD

## c8::integer ##

### `integer()` ###

TBD

### `integer(long long v)` ###

TBD

### `integer(natural v) : magnitude_(v)` ###

TBD

### `integer(const std::string &v)` ###

TBD

### `integer(const integer &v)` ###

TBD

### `integer(integer &&v)` ###

TBD

### `~integer()` ###

TBD

### `auto operator =(const integer &v) -> integer &` ###

TBD

### `auto operator =(integer &&v) -> integer &` ###

TBD

### `auto operator +(const integer &v) const -> integer` ###

TBD

### `auto operator +=(const integer &v) -> integer &` ###

TBD

### `auto operator -(const integer &v) const -> integer` ###

TBD

### `auto operator -=(const integer &v) -> integer &` ###

TBD

### `auto operator >>(unsigned int count) const -> integer` ###

TBD

### `auto operator <<(unsigned int count) const -> integer` ###

TBD

### `auto operator *(const integer &v) const -> integer` ###

TBD

### `auto divide_modulus(const integer &v) const -> std::pair<integer, integer>` ###

TBD

### `auto operator /(const integer &v) const -> integer` ###

TBD

### `auto operator %(const integer &v) const -> integer` ###

TBD

### `auto compare(const integer &v) const -> comparison` ###

TBD

### `auto to_long_long() const -> long long` ###

TBD

### `friend auto operator <<(std::ostream &outstr, const integer &v) -> std::ostream &` ###

TBD

### `auto operator <<=(unsigned int count) -> integer &` ###

TBD

### `auto operator >>=(unsigned int count) -> integer &` ###

TBD

### `auto operator *=(const integer &v) -> integer &` ###

TBD

### `auto operator /=(const integer &v) -> integer &` ###

TBD

### `auto operator %=(const integer &v) -> integer &` ###

TBD

### `auto is_zero() const noexcept -> bool` ###

TBD

### `auto is_negative() const -> bool` ###

TBD

### `auto abs() const -> natural` ###

TBD

### `auto negate() -> integer &` ###

TBD

### `auto gcd(const integer &v) const -> integer` ###

TBD

### `auto operator -() const -> integer` ###

TBD

### `auto operator ==(const integer &v) const -> bool` ###

TBD

### `auto operator !=(const integer &v) const -> bool` ###

TBD

### `auto operator >(const integer &v) const -> bool` ###

TBD

### `auto operator >=(const integer &v) const -> bool` ###

TBD

### `auto operator <(const integer &v) const -> bool` ###

TBD

### `auto operator <=(const integer &v) const -> bool` ###

TBD

## c8::rational ##

### `rational()` ###

TBD

### `rational(long long n, long long d = 1)` ###

TBD

### `rational(integer n, integer d)` ###

TBD

### `rational(double v)` ###

TBD

### `rational(const std::string &v)` ###

TBD

### `rational(const rational &v)` ###

TBD

### `rational(rational &&v)` ###

TBD

### `~rational()` ###

TBD

### `auto operator =(const rational &v) -> rational &` ###

TBD

### `auto operator =(rational &&v) -> rational &` ###

TBD

### `auto operator +(const rational &v) const -> rational` ###

TBD

### `auto operator +=(const rational &v) -> rational &` ###

TBD

### `auto operator -(const rational &v) const -> rational` ###

TBD

### `auto operator -=(const rational &v) -> rational &` ###

TBD

### `auto operator *(const rational &v) const -> rational` ###

TBD

### `auto operator *=(const rational &v) -> rational &` ###

TBD

### `auto operator /(const rational &v) const -> rational` ###

TBD

### `auto operator /=(const rational &v) -> rational &` ###

TBD

### `auto compare(const rational &v) const -> comparison` ###

TBD

### `auto to_double() const -> double` ###

TBD

### `friend auto operator <<(std::ostream &outstr, const rational &v) -> std::ostream &` ###

TBD

### `auto to_parts() const -> std::pair<integer, integer>` ###

TBD

### `auto operator -() const -> rational` ###

TBD

### `auto operator ==(const rational &v) const -> bool` ###

TBD

### `auto operator !=(const rational &v) const -> bool` ###

TBD

### `auto operator >(const rational &v) const -> bool` ###

TBD

### `auto operator >=(const rational &v) const -> bool` ###

TBD

### `auto operator <(const rational &v) const -> bool` ###

TBD

### `auto operator <=(const rational &v) const -> bool` ###

TBD

### `auto is_zero() const noexcept -> bool` ###

TBD

# Implementation #

The code is implemented in 4 layers.  These are digit arrays, and the 3 public classes.  They form a hierarchy, with `c8::natural` being composed from digit arrays, `c8::integer` being composed from `c8::natural`, and `c8::rational` being composed from `c8::integer`.

## Digit Arrays ##

Much like the sort of maths that we might learn in school, all of the operations implemented here are done in terms of digits.  Digits are very much larger in this case, but the principles involved are identical.  The larger the digits, however, the faster it is to compute results.

While individual digits are useful for small numbers, we need to use more than one digit to represent larger numbers.  Within this library this larger representation is a digit array.

Within modern C++ software we strive to avoid exposing low-level implementation details and the digit array layer is a good example of why.  In order to be fast, it makes extensive use of pointer operations that would often be deemed unsafe were they not very carefully controlled.  In this instance they are entirely controlled by the functions in the `c8::natural` class, and that class is designed to use digit arrays in a safe way.  Digit arrays are also intended to be able to support fast inline-assembler implementations so it would be inappropriate to try to force them to use more complex interfaces.