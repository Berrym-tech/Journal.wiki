**Binary Numbers and Base Systems as Fast as Possible**

Binary - Computers turning on and off are represented by the numbers 1 or 0.

Decimal is also known as Base 10
Positional Notation is used for all the base systems.
The basic reason we use base 10 goes back to Roman Numerals and the Egyptian Hieroglyphs. It mainly revolves around the fact that we have 10 fingers which are like 10 digits. 
Anything larger than base 10 we start to add letters for the extra digits after the digit 9.
The letters that we add after base 10 are known as the alpha numeric system.

**Number Systems -- Decimal, Binary, Octal and Hexadecimal**

So when you have used up all the digits in the original Base 10, you have to add a digit to the left and make the digit on the right 0.
You keep doing the rules above until you get to your number.
Binary only has 2 digits, 0 and 1.
We start to do the same thing and follow the same rules as Base 10 but we only use the digits 1 and 0 instead of 0-9.
So the example below is 1010. In binary the way to solve this is to write it out and use a table.

**1 -- 2^3 -- 8**

**0 -- 2^2 -- 0**

**1 -- 2^1 -- 2**

**0 -- 2^0 -- 0**

So for the equation 1010 in binary, it adds up to only 10.
This is the same for Octal and Hexadecimal but those also require the use of letters.

**Signed and Unsigned Numbers**

Binary digits also known as Bits
A computer word is funny enough a unit of data with a set bit or data length.
Assume that a computer runs on 32 bits now and not the standard 64 bits, with unsigned encoding every number between 0 and 2^32 -1 has a unique Encode.
With Encoding, the most significant or important bit has a negative value.
When a bit is signed and a bit is 1 it equals Negative and when it equals 0 it means Positive.

**Hexadecimal Notation**

Unlike Base10 where it is 0-9 Base16 or Hexadecimal has 0-9 plus A-F.
If you would want to convert Base16 to Binary, you split the digits into 4 bit groups. From those groups if any are less than 4 add a few 0’s to the left most group. This should allow you to easily convert the Base16 to Base10.