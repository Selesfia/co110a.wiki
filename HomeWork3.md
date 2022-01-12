Image Reference: <p> https://www.ahirlabs.com/2017/06/09/adder-and-subtractor/
                 <p> https://www.electroniclinic.com/adder-half-adder-and-full-adder-in-digital-electronics/
                 <p> https://www.researchgate.net/figure/16-Bit-Ripple-Carry-adder_fig5_268632532
                 <p> https://tomorrow0w0.gitbooks.io/nand2tetris-homework/content/chapter2/Inc16.html

# HalfAdder
~~~
/**
 * Computes the sum of two bits.
 */

CHIP HalfAdder {
    IN a, b;    // 1-bit inputs
    OUT sum,    // Right bit of a + b 
        carry;  // Left bit of a + b

    PARTS:
    // Put you code here:

    Nand(a=a,b=b,out=c);
    Nand(a=a,b=c,out=d);
    Nand(a=c,b=b,out=e);
    Nand(a=d,b=e,out=sum);
    Nand(a=c,b=c,out=carry);
}
~~~
![](https://github.com/Selesfia/co110a/blob/master/Images/HalfAdder.png)

# FullAdder
~~~
/**
 * Computes the sum of three bits.
 */

CHIP FullAdder {
    IN a, b, c;  // 1-bit inputs
    OUT sum,     // Right bit of a + b + c
        carry;   // Left bit of a + b + c

    PARTS:
    // Put you code here:

    HalfAdder(a=a, b=b, sum=interSum, carry=preCarry);
    HalfAdder(a=interSum, b=c, sum=sum, carry=postCarry);
    Or(a=preCarry, b=postCarry, out=carry);
}
~~~
![](https://github.com/Selesfia/co110a/blob/master/Images/FullAdder.png)

# Adder16
~~~
/**
 * Adds two 16-bit values.
 * The most significant carry bit is ignored.
 */

CHIP Add16 {
    IN a[16], b[16];
    OUT out[16];

    PARTS:
    //Put your code here:

    FullAdder(a=a[15], b=b[15], c=c14, sum=out[15], carry=c15);
    FullAdder(a=a[14], b=b[14], c=c13, sum=out[14], carry=c14);
    FullAdder(a=a[13], b=b[13], c=c12, sum=out[13], carry=c13);
    FullAdder(a=a[12], b=b[12], c=c11, sum=out[12], carry=c12);
    FullAdder(a=a[11], b=b[11], c=c10, sum=out[11], carry=c11);
    FullAdder(a=a[10], b=b[10], c=c9, sum=out[10], carry=c10);
    FullAdder(a=a[9], b=b[9], c=c8, sum=out[9], carry=c9);
    FullAdder(a=a[8], b=b[8], c=c7, sum=out[8], carry=c8);
    FullAdder(a=a[7], b=b[7], c=c6, sum=out[7], carry=c7);
    FullAdder(a=a[6], b=b[6], c=c5, sum=out[6], carry=c6);
    FullAdder(a=a[5], b=b[5], c=c4, sum=out[5], carry=c5);
    FullAdder(a=a[4], b=b[4], c=c3, sum=out[4], carry=c4);
    FullAdder(a=a[3], b=b[3], c=c2, sum=out[3], carry=c3);
    FullAdder(a=a[2], b=b[2], c=c1, sum=out[2], carry=c2);
    FullAdder(a=a[1], b=b[1], c=c0, sum=out[1], carry=c1);
    FullAdder(a=a[0], b=b[0], c=false, sum=out[0], carry=c0);
}
~~~
![](https://github.com/Selesfia/co110a/blob/master/Images/Adder16.png)

# Inc16
~~~
/**
 * 16-bit incrementer:
 * out = in + 1 (arithmetic addition)
 */

CHIP Inc16 {
    IN in[16];
    OUT out[16];

    PARTS:
   // Put you code here:

    HalfAdder(a=in[0], b=true, sum=out[0], carry=w0);
    HalfAdder(a=in[1], b=w0, sum=out[1], carry=w1);
    HalfAdder(a=in[2], b=w1, sum=out[2], carry=w2);
    HalfAdder(a=in[3], b=w2, sum=out[3], carry=w3);
    HalfAdder(a=in[4], b=w3, sum=out[4], carry=w4);
    HalfAdder(a=in[5], b=w4, sum=out[5], carry=w5);
    HalfAdder(a=in[6], b=w5, sum=out[6], carry=w6);
    HalfAdder(a=in[7], b=w6, sum=out[7], carry=w7);
    HalfAdder(a=in[8], b=w7, sum=out[8], carry=w8);
    HalfAdder(a=in[9], b=w8, sum=out[9], carry=w9);
    HalfAdder(a=in[10], b=w9, sum=out[10], carry=w10);
    HalfAdder(a=in[11], b=w10, sum=out[11], carry=w11);
    HalfAdder(a=in[12], b=w11, sum=out[12], carry=w12);
    HalfAdder(a=in[13], b=w12, sum=out[13], carry=w13);
    HalfAdder(a=in[14], b=w13, sum=out[14], carry=w14);
    HalfAdder(a=in[15], b=w14, sum=out[15], carry=w15);
}
~~~
![](https://github.com/Selesfia/co110a/blob/master/Images/Inc16.jpg)