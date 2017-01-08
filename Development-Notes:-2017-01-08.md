The initial version of the library just supports natural numbers (zero and positive integers), although these are intended to be used as the basis of building quite a few more types later.

The first version is intended to have a straightforward implementation, rather than being designed for the highest levels of performance.  The code supports an initial set of C++ operators: +, -, *, /, %, <<, >>, and bit counting.  The << stream operator is also available.

From the outset there are a small set of unit tests that will be extended over time.  The unit test infrastructure also includes performance tests so that we can see how fast each operation is.  The performance numbers will let us assess the effects of any improvements over time.