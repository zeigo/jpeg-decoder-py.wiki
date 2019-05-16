A component can be encoded within several scans.

## spectral selection
The biggest change is that the zig-zag sequence of coefficients is segmented into **bands**. A band is defined in the scan header by specifying the starting and ending indices in the zig-zag sequence, (ss, se). For example, if a scan header defines ss = 9, se = 15, then the coefficients with the index between 9 and 15 in all blocks of a MCU are encoded in this scan.

DC coefficients are always encoded separately from AC coefficients, and only scans which encode DC
coefficients may have interleaved blocks from more than one component. All other scans shall have only one component.

So in a scan, we can
- just iterate over DCs of all blocks of component A(A_block1 DC, A_block2 DC, A_block3 DC...)
- iterate over interleaved DCs (MCU1 A1 DC, MCU1 A2 DC, MCU1 B DC, MCU2 A1 DC, MCU2 A2 DC, MCU2 B DC ...)
- iterate over AC bands of all blocks of component A(A_block1 AC9-15, A_block2 AC9-15, ...)

If spectral selection is used alone and the following successive approximation is not used, the encoding procedure is very similar. For DC, it is completely the same. For AC, the only difference comes from the introduction of EOBn.

### EOBn

the Huffman code tables are extended to include coding of runs of End-Of-Bands (EOBs)

EOBn | EOB run length
---|---
EOB0 | 1
EOB1 | 2...3    
EOB2 | 4...7
EOB14 | 16384...32767

EOBn, n=0-14, can represent length within [2^n, 2^(n+1))

`EOBrun` specifies the run length of EOB.
If `EOBrun`  is 5, it means the remaining ACs in the current band are 0, and the following 4 bands are all 0. 4 < 5 < 8, so the `n` is 2, `EOBrun` - `2^n` is 1, use `n` bits [0,1] to represent 1. Like (runlength, magnitude), (0, n) forms a byte, which is `EOBn`. Then `EOBn` is Huffman-encoded, the codeword is append to output stream, bits [0,1] follows.

## successive approximation
If successive approximation is used, the coefficients are reduced in precision by the point transform. The successive approximation bit position parameter Al specifies the actual point transform, and the high four bits (Ah) – if there are preceding scans for the band – contain the value of the point transform used in those preceding scans. If there are no preceding scans for the band, Ah is zero.

Each scan which follows the first scan for a given band progressively improves the precision of the coefficients by one bit, until full precision is reached.

It can combine with spectral selection.

### point transform

- The point transform for the AC coefficients is an integer divide by 2^Al. AC // (1 << Al) 
- The point transform for the DC coefficients is an arithmetic-shift-right by Al bits. DC >> Al

Integer division rounds toward zero, shift-right truncates LSB.

value | divide by 2 | shift-right 1 bit
---|---|---
+3 | +1 | +1
+2 | +1 | +1
+1 | 0 | 0
0 | 0 | 0
-1 | 0 | -1
-2 | -1 | -1
-3 | -1 | -2
-4 | -2 | -2
-5 | -2 | -3

divide and multiply can get value with less precision.

With a divide by 2 we would get non-uniform quantization of the DC values; therefore we use the shift-right arithmetic operation

The output of the decoder is rescaled by multiplying by 2^Al

### DC first scan

DC shall be reduced in precision by the point transform, and encoded in the same way as sequential DC encoding.

### DC subsequent scan

The least significant bit of the point transformed DC shall be appended to output stream without compression or modification, except for byte stuffing.

(DC >> Al) & 1

### AC first scan
AC shall be reduced in precision by the point transform, and encoded in the same way as spectral selection DC encoding.

### AC subsequent scan

One of the most complex processes in JPEG encoding.

AC shall be reduced in precision by the point transform. If the value is 0 or ± 1, the point transformed value in the previous scan for the same AC is 0.

Example: When 8,9 are divided by 8, we get 0,1. So if divided by 16, the result must be 0.

Each non-zero point transformed coefficient that has a zero history (i.e. that has a value ± 1, and therefore has not been coded in a previous scan) is defined by a composite 8-bit run length-magnitude value of the form:
RRRRSSSS

The four most significant bits, RRRR, give the number of zero coefficients that are between the current coefficient and the previously coded coefficient (or the start of band). Coefficients with non-zero history (a non-zero value coded in a previous scan) are skipped over when counting the zero coefficients. The four least significant bits, SSSS, provide the magnitude category of the non-zero coefficient; for a given component the value of SSSS can only be 1.

The run length-magnitude composite value is Huffman coded and each Huffman codeword is followed by additional bits:
- rule a: One bit codes the sign of the newly non-zero coefficient. A 0-bit codes a negative sign; a 1-bit codes a positive sign.
- rule b: For each coefficient with a non-zero history, one bit is used to code the correction. It's calculated as `abs(point_transform(AC)) & 1`. A 0-bit means no correction and a 1-bit means that one shall be added to the (scaled) decoded magnitude of the coefficient.

Whenever zero runs are coded with ZRL or EOBn codes, correction bits for those coefficients with non-zero history contained within the zero run are appended according to rule b above.

Suppose a band of point-transformed ACs, and the next band is not all 0.
```
0 8 0 1 0 7 (15, 0) 1 5 (remaining all 0)
```
1. The first non-zero AC with zero-history is 1, before it there are two 0, and one 1. RRRR = 0010, SSSS = 0001, 16*RRRR+SSSS = 33, 33 is Huffman encoded and the code is appended to output stream.
According to rule a, bit 1 is appended. According to rule b, (8 & 1) is appended.
2. Then we find sixteen 0, it's ZRL. RRRR=1111, SSSS=0000. After Huffman encoding, according to rule b, (7 & 1) is appended.
3. We find 1. RRRR=0000, SSSS=0001. Also, Huffman encoding and applying rule a.
4. We find EOB0. RRRR=0000, SSSS=0000. Huffman encoding and applying rule b for 5.