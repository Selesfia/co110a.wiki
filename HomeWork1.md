# NOT Gate
~~~
/**
 * Not gate:
 * out = not in
 */

CHIP Not {
    IN in;
    OUT out;

    PARTS:
    // Put your code here:
    Nand(a=in, b=in, out=out);
}
~~~
![](https://github.com/Selesfia/co110a/blob/master/Images/NOTGate.jpg)

# AND Gate
~~~
/**
 * And gate: 
 * out = 1 if (a == 1 and b == 1)
 *       0 otherwise
 */

CHIP And {
    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
    Nand(a=a, b=b, out=ab);
    Not(in=ab, out=out);
}
~~~
![](https://github.com/Selesfia/co110a/blob/master/Images/ANDGate.png)

# OR Gate
~~~
/**
 * Or gate:
 * out = 1 if (a == 1 or b == 1)
 *       0 otherwise
 */

CHIP Or {
    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
    Nand(a=a, b=a, out=c);
    Nand(a=b, b=b, out=d);
    Nand(a=c, b=d, out=out);
}
~~~
![](https://github.com/Selesfia/co110a/blob/master/Images/ORGate.png)

# XOR Gate
~~~
/**
 * Exclusive-or gate:
 * out = not (a == b)
 */

CHIP Xor {
    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
    
    Nand(a=a,b=b,out=c);
    Nand(a=a,b=c,out=d);
    Nand(a=c,b=b,out=e);
    Nand(a=d,b=e,out=out);
}
~~~
![](https://github.com/Selesfia/co110a/blob/master/Images/XORGate.png)

# Mux Gate
~~~
/** 
 * Multiplexor:
 * out = a if sel == 0
 *       b otherwise
 */

CHIP Mux {
    IN a, b, sel;
    OUT out;

    PARTS:
    // Put your code here:
    Nand(a=sel,b=sel,out=nsel);

    Nand(a=a,b=nsel,out=q);
    Nand(a=q,b=q,out=r);

    Nand(a=sel,b=b,out=w);
    Nand(a=w,b=w,out=t);


    Nand(a=r, b=r, out=c);
    Nand(a=t, b=t, out=d);
    Nand(a=c,b=d,out=out);
}
~~~
![](https://github.com/Selesfia/co110a/blob/master/Images/MUXGate.png)

# DMux Gate
~~~
/**
 * Demultiplexor:
 * {a, b} = {in, 0} if sel == 0
 *          {0, in} if sel == 1
 */

CHIP DMux {
    IN in, sel;
    OUT a, b;

    PARTS:
    // Put your code here:

    Nand(a=sel, b=sel, out=nsel);

    Nand(a=in, b=nsel, out=c);
    Nand(a=c, b=c, out=a);

    Nand(a=in, b=sel, out=e);
    Nand(a=e, b=e, out=b);
}
~~~
![](https://github.com/Selesfia/co110a/blob/master/Images/DMuxGate.png)