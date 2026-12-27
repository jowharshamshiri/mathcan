# mathcan

The math that Rattle's standard library lacks, for programs that count beyond 128 bits or add floats exactly: integers
of any size, the exact sum of floats, the length of a vector, products by powers of two, and 16-bit floats.

```rattle
use mathcan::{BigInt, BigIntError, fsum};

/// 2^`n` - 1.
fn mersenne(n: u64) -> Result<BigInt, BigIntError> {
    let power = BigInt::from(2u64).power(n)?;
    Ok(power.subtract(&BigInt::from(1u64)))
}

// mersenne(127)?.to_text(10)? is "170141183460469231731687303715884105727".
// fsum(&[1e16, 1.0, -1e16]) is 1.0, where adding from left to right gives 0.0.
```

Sines, logarithms, powers, roots and rounding are not here: they are methods of `f64` in the standard library.

## Interface

```rattle
pub const MAX_BITS: u64 = 1 << 30;

pub struct BigInt;      // Clone, Drop, Debug, PartialEq, Eq, Display, FromStr;
                        // From<i64>, From<u64>, From<i128>, From<u128>, and TryFrom<&BigInt> for those four
impl BigInt {
    pub fn zero() -> BigInt
    pub fn is_zero(&self) -> bool
    pub fn is_negative(&self) -> bool
    pub fn bit_length(&self) -> u64
    pub fn compare(&self, other: &BigInt) -> Ordering
    pub fn from_text(text: &str, radix: u32) -> Result<BigInt, BigIntError>
    pub fn to_text(&self, radix: u32) -> Result<String, BigIntError>
    pub fn from_f64(x: f64) -> Option<BigInt>
    pub fn to_f64(&self) -> f64
    pub fn negate(&self) -> BigInt
    pub fn add(&self, other: &BigInt) -> BigInt
    pub fn subtract(&self, other: &BigInt) -> BigInt
    pub fn multiply(&self, other: &BigInt) -> Result<BigInt, BigIntError>
    pub fn multiply_by(&mut self, factor: u32) -> Result<(), BigIntError>
    pub fn divide(&self, divisor: &BigInt) -> Result<(BigInt, BigInt), BigIntError>
    pub fn power(&self, exponent: u64) -> Result<BigInt, BigIntError>
    pub fn shift_left(&self, count: u64) -> Result<BigInt, BigIntError>
    pub fn shift_right(&self, count: u64) -> BigInt
    pub fn not(&self) -> BigInt
    pub fn and(&self, other: &BigInt) -> BigInt
    pub fn or(&self, other: &BigInt) -> BigInt
    pub fn xor(&self, other: &BigInt) -> BigInt
}

pub enum BigIntError {  // Clone, Copy, Debug, PartialEq, Eq, Display, Error
    DivisionByZero, TooLarge, OutOfRange, InvalidRadix, NoDigits, InvalidDigit { at: usize },
}

pub fn fsum(values: &[f64]) -> f64
pub fn hypot(coordinates: &[f64]) -> f64
pub fn ldexp(x: f64, exponent: i32) -> f64
pub fn to_f16_bits(x: f64) -> u16
pub fn from_f16_bits(bits: u16) -> f64
```

## What each does

### Integers

- `multiply_by` is `multiply` in place, for a small factor. After an error the integer is as it was.
- `divide` gives the quotient, rounded toward zero, and the remainder, which has the sign of the dividend.
- `shift_right` rounds toward -∞, so -1 stays -1.
- `not`, `and`, `or` and `xor` see a negative integer as two's complement of unbounded width: `not` of `a` is -`a` - 1.
- `bit_length` leaves the sign out: it is 0 for zero, and 8 for 255 and for -255.
- `from_text` reads digits in a radix from 2 to 36, after a `+`, a `-` or neither, with letters in either case. It takes no spaces,
  no underscores and no `0x`. `to_text` writes lowercase letters. `Display`, `Debug` and `FromStr` use radix 10, and ignore a
  format's width and flags.
- `from_f64` drops the fraction, and gives `None` for a NaN or an infinity.
- `to_f64` gives the nearest double, ties to even, and an infinity beyond the largest double.
- There is no `Ord`: call `compare`.

| Error | When |
|---|---|
| `DivisionByZero` | the divisor is zero |
| `TooLarge` | the result of `multiply`, `multiply_by`, `power`, `shift_left` or `from_text` would have more than `MAX_BITS` bits |
| `OutOfRange` | `try_from` meets an integer that its type cannot hold |
| `InvalidRadix` | the radix is not from 2 to 36 |
| `NoDigits` | the text is empty, or only a sign |
| `InvalidDigit { at }` | the byte at index `at` is no digit of the radix |

A text with too many digits for `MAX_BITS` is `TooLarge` before its digits are looked at.

### Floats

- `fsum` adds the values exactly and rounds once, to nearest with ties to even. The order of the values makes no
  difference. No values, or only -0, give -0.
- `hypot` is the root of the sum of the squares. Only a length beyond the largest double overflows. No coordinates give +0.
- `ldexp` is `x` × 2^`exponent`, rounded once, to nearest with ties to even.
- `to_f16_bits` gives the bits of the nearest binary16 number, ties to even: an infinity from 65520 on. `from_f16_bits` is exact.
- A NaN gives a NaN, whose sign and other bits may be any. An infinity wins over a NaN in `hypot`, and two opposite
  infinities give a NaN in `fsum`.

## Limits

- `multiply`, `multiply_by`, `power`, `shift_left` and `from_text` give at most `MAX_BITS` bits, 128 MiB. `add`, `subtract`, `not`, `and`, `or` and
  `xor` have no limit, and give at most one bit more than their longer operand has.
- **`MAX_BITS` does not bound the time.** `multiply`, `divide`, `power`, `from_text` and `to_text` take time that grows with the square of
  the length. One call on integers near the limit can take days. If the input is not yours, look at `bit_length`, or at the
  length of the text, before the call.
- Everything else takes time in proportion to its input. `fsum` and `hypot` allocate nothing.

## What is proved

`rack build` checks this, with Rattle toolchain 0.27.376: every function ends, never panics and stays in bounds, for
every argument, and does nothing beside its result but allocate memory: it reads and writes no file, clock or device.
So a crate that limits what its own functions may do can call them. No function has a precondition. Printing with
`Display` or `Debug` is only proved to stay in bounds. As with any Rattle code, running out of memory or stack is not
covered.

**Only tested:** that the results are right. No contract states them. The expected values were worked out apart from this
code, on Python's exact integers and fractions:

- integers: signs, carries across limbs, the rare step of long division that corrects a digit, both ends of the standard
  integer types, ten radixes, and the size limit;
- `fsum`, `hypot` and `ldexp`: ties, subnormals, cancellation, and both ends of the range. How close `hypot` comes to the nearest double
  is not known in general: it gave that double in every case tried;
- 16-bit floats: all 65,536 of them, and the doubles at and beside each point halfway between two.

Rattle is experimental research software: a proof is checked by that toolchain, under the assumptions that the
toolchain's proof report states. A program built with proofs off has only the tests.

## Standard

Doubles are the binary64 of IEEE 754-2019, and 16-bit floats its binary16.

## What it does not do

- Greatest common divisors, modular powers, primes and roots of integers.
- Gamma and error functions, and taking a double apart.
- Cryptography: the time that an operation takes depends on the values.

## Licence

Apache-2.0. `ldexp` is made from musl's `scalbn`, which has the MIT licence: [NOTICE](NOTICE) holds its text.
