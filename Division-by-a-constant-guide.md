# Description

Division is one of the most expensive arithmetic operations a CPU can perform. However, if a divisor is known ahead of time it can be replaced with multiplication with a magic number + shift, which tends to be much faster and has constant time performance. This optimization can also be beneficial if the divisor is not known ahead of time but is reused multiple times.

This library includes this optimization for both division and modulo through the `_divP` and `_modP` functions. Notably, our method allows each element to be divided by different divisors unlike other implementations, which divide all elements by the same scalar value.

Only unsigned 8, 16, and 32 bit integers are supported so far.

# Calculating the precomputed divisor(s)
The `_divP` and `_modP` functions expect a `sseCom_divMagic` struct input for the divisor, which is precomputed “magic” constant that is calculated based on the divisors (both use the same constants).

Keep in mind that **calculating the magic numbers tends to be slower than doing the divisor directly**, so this should only be used for divisors known at compile time or when you are dividing multiple vectors using the same divisors. However, doing `_divP(numerator, _getDivMagic_set1(divisor))` might be faster on some CPUs than `_div(numerator, _mm_set1(divisor))` when using a variable scalar divisor.

**Note: Only works with divisors greater than 1.**

To obtain this struct, you can use one of the following functions:

***

### Different divisors from literals: `_getDivMagic_set`

Individually sets all divisors using multiple scalar values. This is designed to be used with **literal constants only** and should compile down to a constant. This uses the same ordering as the `_mm_set_` Intel Intrinsics functions, which sets from most significant element first (reverse order than setting then loading from an array). 

Equivalent to: `_div_u32x4(numerator, _mm_set_epi32(div4th, div3rd, div2nd, div1st))`

***

### Same divisor from scalar: `_getDivMagic_set1`

Sets all divisors to be the same magic value based on a single, scalar divisor. The divisor can be either a constant or a variable. 

Equivalent to: `_div_u32x4(numerator, _mm_set1_epi32(divisor))`

***

### Variable divisors from vector: `_getDivMagic`

Calculates the magic constants based on a vector input. This is designed for the case where the divisors are not known ahead of time but will be reused multiple times. 

Equivalent to: `_div_u32x4(numerator, divisor)`


# Magic structs info

| Struct name | Element type | Size |
| - | - | - |
| `sseCom_divMagic_u8`  | Unsigned 8-bit int  | 32 bytes |
| `sseCom_divMagic_u16` | Unsigned 16-bit int | 32 bytes |
| `sseCom_divMagic_u32` | Unsigned 32-bit int | 64 bytes |

# Credits
Based on technique by Daniel Lemire, Owen Kaser, and Nathan Kurz from the paper "*Faster Remainder by Direct Computation: Applications to Compilers and Software Libraries*"  [arXiv:1902.01961](https://arxiv.org/abs/1902.01961)

Also, see [libdiv](https://github.com/ridiculousfish/libdivide/) if you only need to divide by a vector scalar value. It may be a bit faster than our method, but is slower to calculate the magic constant.