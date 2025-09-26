# All supported operations

Each public function in this library will have the following signature:

`_<str:operation name>_<char:type><int:bit width>x<int:elements>[str:Lo|Hi]`

This list details the `_<str:operation name>` portion of that signature. Suffixed to all those is their data type which is one of the following:
|  | 8-bit | 16-bit | 32-bit | 64-bit |
| :-: | :-: | :-: | :-: | :-: |
| **Signed int**  | `i8x16` | `i16x8` | `i32x4` | `i64x2` |
| **Unsigned int**  | `u8x16` | `u16x8` | `u32x4` | `u64x2` |
| **Floating point** |  |  | `f32x4` | `f64x2` |
| **Elements/vector** | 16 | 8 | 4 | 2 |

## Sum all elements
*Function signature `_sum`*

Adds all elements within a vector together and returns a single scalar value.

**Note:** Only available for unsigned 8-bit integers


## Square root
*Function signature `_sqrt`*

Calculates the integer square root ⌊√n⌋ of each unsigned integer.


## Saturation addition
*Function signature `_addSat`*

Add corresponding elements together but clamps their value to their maximum/minimum representable value instead of wrapping.


## Saturation subtraction
*Function signature `_subSat`*

Subtracts corresponding elements together but clamps their value to their maximum/minimum representable value instead of wrapping.


## Compare greater/less than
*Function signatures `_cmpGrt`, `_cmpGrtEq`, `_cmpLss`, `_cmpLssEq`, `_cmpEq`*

Compare elements for greater or less than. If the condition is true, the corresponding element is set to all 1s.

**Note:** Only unsigned comparisons and signed 64-bit are provided as other signed integers are well supported by SSE2.


## Maximum
*Function signature `_max`*

Returns the element which is larger (or equal).


## Zero extension (unsigned to larger unsigned)
*Function signature `_zeroExtend[Lo|Hi]`*

Converts unsigned integers to double width unsigned by extending each element with zeros. You can only extend half of all elements at a time (the upper or lower half based on the `Lo`/`Hi` suffix).


## Sign extension (signed to larger signed)
*Function signature `_signExtend[Lo|Hi]`*

Converts signed integers to double width signed type by extending each element with their sign bit. You can only extend half of all elements at a time (the upper or lower half based on the `Lo`/`Hi` suffix).


## Truncation (Convert to half width by removing upper bits)
*Function signature `_trunc`*

Converts integer elements to half width type by discarding their upper bits. This function takes two arguments:
1. The truncated elements to be placed in the result’s **lower** half
2. The truncated elements to be placed in the result’s **upper** half


## Half width via saturation
*Function signature `_satConvert`*

Converts integer elements to half width by clamping their value to the nearest representation if it can’t be represented in their smaller width. This function takes two arguments:
1. The elements to be placed in the result’s **lower** half
2. The elements to be placed in the result’s **upper** half


## Integer to float conversion
*Function signature `_convert[Lo|Hi]`*

Converts integer element to a floating-point type. When converting between different widths:
- **Float width < integer**: Their values are placed in the results lower half and their upper half is zeroed.
- **Float width > integer**: Their will be two functions for either converting only the upper input or lower integers to floats.


## Float to integer conversion (truncation)
*Function signature `_convert[Lo]`*

Converts floating point elements into integer type via truncation (round towards zero). If the float’s value is too great in magnitude to be represented by the integer, the result is undefined. However, for converting a negative float into a unsinged integer the result will be equivalent to converting to a signed type then casting to unsigned (only if it is in range of that signed type).


## Convert from two’s complement to sign-and-magnitude
*Function signature `_toSignAndMag`*

Converts signed integers from their typical two’s complement representation to their equivalent sign-and-magnitude representation. -INT_MIN is undefined.


## Division by a variable
*Function signature `_div`*

Divides integers by their corresponding divisor element. Performs the convention floor definition of integer division. Dividing by zero and “INT_MIN/-1” is undefined behavior and may not always produce any arithmetic exceptions.

**Note:** This is relatively expensive. Use the “division by a constant” version instead if you reuse the same divisor vector or it known at compile time.


## Modulo by a variable
*Function signature `_mod`*

Calculates the remainder/modulo (n%d) between corresponding unsigned integer elements. If your divisor is zero, the result is undefined.

**Note:** This is relatively expensive. Use the “modulo by a constant” version instead if you reuse the same divisor vector or it known at compile time.


## Division by a constant
*Function signature `_div**P**`*

*See the [Division by a constant guide](Division-by-a-constant-guide) for a more detailed description*


Divides unsigned integers by precomputed divisor magic vector. Each numerator element can have a unique divisor, they are not required to be the same.

You should either use a compile time constant for the divisor or only calculate the magic numbers once and then reuse them multiple times. Calculating the magic number is more expensive than doing the division normally. To obtain the precomputed magic vector, you need to use either one of the following functions:
- `_getDivMagic`: Calculate the magic numbers based on a variable vector input. Use this is you don’t know your divisors at compile time.
- `_getDivMagic _set`: Manually set each individual divisor based on scalar values. Sets the most significant element first to least significant. **Only use this for compile time constants!**
- `_getDivMagic _set1`: Set all divisors to be a single scalar value. It shouldn’t be that bad to use a runtime value.

**Note:** This should be substantially faster than the regular division function if your divisors are known ahead of time or are reused multiple times. Keep in mind calculating the magic numbers might be more expensive than doing regular division.

The 8 and 32-bit methods **only work with divisors greater than 1!** Well the 16 & 64-bit functions works with only non-zero value.


## Modulo by a constant
*Function signature `_mod**P**`*

Calculates the modulo (n%d) using a precomputed magic number. See the [Division by a constant guide](Division-by-a-constant-guide).


## Get most significant bit of each element (movemask)
*Function signature `_getMsb`*

Gets the most significant bit of each vector element into a scalar bit array.


## Low multiplication
*Function signature `_mulLo`*

Multiplies corresponding elements and returns the lower bits of the double width intermediate product (e.g: i8 * i8 => (i8)i16). This is equivalent to performing a scalar multiplication.


## High multiplication
*Function signature `_mulHi`*

Multiplies corresponding elements and returns the upper bits of the double width intermediate product (e.g: i8 * i8 => i16 >> 8).

**Note:** The 64-bit function is only available on platforms that support the `__int128_t` type or MSVC’s intrinsics.


## Full multiplication
*Function signature `_mulFull`*

Multiplies corresponding elements and returns their full, double width product. (e.g: i8 * i8 => i16)

You can only multiply half of the elements at a time (the upper or lower half based on the `Lo`/`Hi` suffix).


## Negation
*Function signature `_negate`*

Negates each signed integer element. (e.g: -n)


## Conditional negation
*Function signature `_condNegate`*

If the corresponding conditional mask input is set to all ones, the element is negated.

**Note:** The mask must either be all ones or all zeros.


## Logical shift
*Function signature `_shift[L|R] `*

Shift all integer elements left or right by the amount specified by the immediate value, well shifting in zeros.


## Arithmetic shift
*Function signature `_signShiftR`*

Shift all integer elements right by the amount specified by the immediate value, well shifting in their sign bit.

## Variable logical shift
*Function signature `_shift[L|R]var`*

Shift each integer element left/right individually by the amount specified by the corresponding element, well shifting in zeros. If the shift amount is greater than the element's width, the amount is modulo the element size. (e.g: `i8 << 10` = `i8 << 2`)

## Shuffle Low & High
*Function signature `_shuffleLoHi `*

Using a bit mask known at compile time, select elements from the first vector to be the result’s lower elements and use another mask to select the second vector to be the result’s upper elements. You can use the provided macro `_MM_SHUFHALF(idx1, idx0)` as the mask input to use index notation instead.

## Variable shuffle
*Function signature `_shuffleVar`*

Shuffle elements by using the corresponding variable elements as indexes. The indexes are the same width as the elements being shifted, with only the bits that are in range being considered. There is **no** special behavior for the most significant bit (unlike `_mm_shuffle_epi8`).