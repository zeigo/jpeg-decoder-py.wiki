We only talk about baseline sequential and progressive.

## file structure
A JPEG file consists of a sequence of segments which each starts with a two-bytes marker. The first byte is 0XFF, and the second is not 00 or FF, indicating the marker type. 

Some segments only have two bytes. Others' marker can be followed by two bytes length. The length encodes the number of bytes of this segment, excluding the two bytes marker. Some markers are followed by entropy-coded data; the length of such a marker does not include the entropy-coded data.

Big-endian, b1, b2, len = 256 * b1 + b2

**Byte stuffing**: 0XFF 00. Within the entropy-coded data, after any 0xFF byte, a 0x00 byte is inserted by the encoder before the next byte, so that there does not appear to be a marker. Decoders must skip this 0x00 byte. 

Some important marker
### SOI
start of image 
- 0XFF D8

### APP0
Application specific, JFIF metadata
- 0XFF E0
- 2b length

### APP1
Application specific, Exif metadata
- 0XFF E1
- 2b length


### SOF0
start of frame for baseline DCT, Huffman encoding. An image contains only one frame in the cases of sequential and progressive coding processes.
- 0XFF C0
- 2b length
- 1b precision of component samples, often 8 bit
- 2b image height, 0-65535
- 2b image width
- 1b number of source image components, 3 YCbCr, 1 Y

There can be multiple following parts which each represents a component.
- 1b compoent identifier, waiting for selection
- 4 bit horizontal sampling factor, 1,2,4
- 4 bit vertical sampling factor
- 1b QT selector

### SOF2
start of frame for progressive, the structrue is the same as SOF0

- 0xFF C2

### DQT
define quantization table(s)
- 0XFF DB
- 2b length

There can be multiple following parts which each represents a QT.
- 4 bit QT element precision, 0 for 8 bit, 1 for 16 bit
- 4 bit QT destination identifier, 0-3
- n bytes QT, n = 64*(precision value + 1), specifies 64 elements of QT in zigzag order.

### DHT
define Huffman table(s)
- 0XFF C4
- 2b length

There can be multiple following parts which each represents a HT.
- 4 bit table class, 0 for DC or lossless, 1 for AC
- 4 bit HT destination identifier
- 16b BITS. The ith byte in BITS is the number of codewords that have i bits.
- n bytes HUFFVAL, n = sum(BITS), containing the symbol
values to be associated with those codewords as described above

### SOS
start of scan
- 0XFF DA
- 2b length
- 1b number of image components in a scan, 1 = non-interleaved, >1 = interleaved

There can be multiple following parts which each represents a component in scan.
- 1b scan component selector, select the component specified in the frame
- 4 bit DC entropy coding table destination selector,
- 4 bit AC entropy coding table destination selector

- 1b Ss, start of spectral selection, the first DCT coefficient in each block in zig-zag order which shall be coded in the scan, 0 for sequential, 0-63 for progressive
- 1b Se, end of spectral selection, the last DCT coefficient in each block in zig-zag order which shall be
coded in the scan. 63 for sequential. (Ss, Se) = (9, 15) means band 9-15.
- 4 bit Ah, successive approximation bit position high, 0 for sequential, This parameter shall be set to zero for the first scan of each band of coefficients
- 4 bit Al, successive approximation bit position low, 0 for sequential. 

This marker is immediately followed by entropy-encoded data.

Some scan example
```
# Initial DC scan for Y,Cb,Cr (lowest bit not sent)
0,1,2: 0-0, 0, 1 ;
# First AC scan: send first 5 Y AC coefficients, minus 2 lowest bits:
0: 1-5, 0, 2 ;
# Send all Cr,Cb AC coefficients, minus lowest bit:
# (chroma data is usually too small to be worth subdividing further;
# but note we send Cr first since eye is least sensitive to Cb)
2: 1-63, 0, 1 ;
1: 1-63, 0, 1 ;
# Send remaining Y AC coefficients, minus 2 lowest bits:
0: 6-63, 0, 2 ;
# Send next-to-lowest bit of all Y AC coefficients:
0: 1-63, 2, 1 ;
# At this point we’ve sent all but the lowest bit of all coefficients.
# Send lowest bit of DC coefficients
0,1,2: 0-0, 1, 0 ;
# Send lowest bit of AC coefficients
2: 1-63, 1, 0 ;
1: 1-63, 1, 0 ;
# Y AC lowest bit scan is last; it’s usually the largest scan
0: 1-63, 1, 0 ;
```


### EOI
end of image 
- 0XFF D9
