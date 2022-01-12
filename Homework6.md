# RAM64
~~~
CHIP RAM64 {
    IN in[16], load, address[6];
    OUT out[16];

    PARTS:
    // Put your code here:

    DMux8Way(in=load, sel=address[0..2], a=loadA, b=loadB, c=loadC, d=loadD, e=loadE, f=loadF, g=loadG, h=loadH);
    RAM8(in=in, load=loadA, address=address[3..5], out=outA);
    RAM8(in=in, load=loadB, address=address[3..5], out=outB);
    RAM8(in=in, load=loadC, address=address[3..5], out=outC);
    RAM8(in=in, load=loadD, address=address[3..5], out=outD);
    RAM8(in=in, load=loadE, address=address[3..5], out=outE);
    RAM8(in=in, load=loadF, address=address[3..5], out=outF);
    RAM8(in=in, load=loadG, address=address[3..5], out=outG);
    RAM8(in=in, load=loadH, address=address[3..5], out=outH);

    Mux8Way16(a=outA, b=outB, c=outC, d=outD, e=outE, f=outF, g=outG, h=outH, sel=address[0..2], out=out);
}
~~~
![](https://github.com/Selesfia/co110a/blob/master/Images/RAM64.jpg)

# RAM512
~~~
CHIP RAM512 {
    IN in[16], load, address[9];
    OUT out[16];

    PARTS:
    // Put your code here:

    DMux8Way(in=load, sel=address[0..2], a=loadA, b=loadB, c=loadC, d=loadD, e=loadE, f=loadF, g=loadG, h=loadH);

    RAM64(in=in, load=loadA, address=address[3..8], out=outA);
    RAM64(in=in, load=loadB, address=address[3..8], out=outB);
    RAM64(in=in, load=loadC, address=address[3..8], out=outC);
    RAM64(in=in, load=loadD, address=address[3..8], out=outD);
    RAM64(in=in, load=loadE, address=address[3..8], out=outE);
    RAM64(in=in, load=loadF, address=address[3..8], out=outF);
    RAM64(in=in, load=loadG, address=address[3..8], out=outG);
    RAM64(in=in, load=loadH, address=address[3..8], out=outH);

    Mux8Way16(a=outA, b=outB, c=outC, d=outD, e=outE, f=outF, g=outG, h=outH, sel=address[0..2], out=out);

}
~~~
![](https://github.com/Selesfia/co110a/blob/master/Images/RAM512.jpg)

# RAM4K
~~~
CHIP RAM4K {
    IN in[16], load, address[12];
    OUT out[16];

    PARTS:
    // Put your code here:

   DMux8Way(in=load, sel=address[0..2], a=loadA, b=loadB, c=loadC, d=loadD, e=loadE, f=loadF, g=loadG, h=loadH);RAM512(in=in, load=loadA, address=address[3..11], out=outA);
   RAM512(in=in, load=loadB, address=address[3..11], out=outB);
   RAM512(in=in, load=loadC, address=address[3..11], out=outC);
   RAM512(in=in, load=loadD, address=address[3..11], out=outD);
   RAM512(in=in, load=loadE, address=address[3..11], out=outE);
   RAM512(in=in, load=loadF, address=address[3..11], out=outF);
   RAM512(in=in, load=loadG, address=address[3..11], out=outG);
   RAM512(in=in, load=loadH, address=address[3..11], out=outH);
   Mux8Way16(a=outA, b=outB, c=outC, d=outD, e=outE, f=outF, g=outG, h=outH, sel=address[0..2], out=out);
~~~
![](https://github.com/Selesfia/co110a/blob/master/Images/RAM4K.jpg)

# RAM16K
~~~
CHIP RAM16K {
    IN in[16], load, address[14];
    OUT out[16];

    PARTS:
    // Put your code here:

    DMux4Way(in=load, sel=address[0..1], a=loadA, b=loadB, c=loadC, d=loadD);

    RAM4K(in=in, load=loadA, address=address[2..13], out=outA);
    RAM4K(in=in, load=loadB, address=address[2..13], out=outB);
    RAM4K(in=in, load=loadC, address=address[2..13], out=outC);
    RAM4K(in=in, load=loadD, address=address[2..13], out=outD);

    Mux4Way16(a=outA, b=outB, c=outC, d=outD, sel=address[0..1], out=out);
}
~~~
![](https://github.com/Selesfia/co110a/blob/master/Images/RAM16K.png)

# PC
~~~
CHIP PC {
    IN in[16],load,inc,reset;
    OUT out[16];

    PARTS:
    // Put your code here:

    Inc16(in=loop,out=out1);

    Mux16(a=loop,b=out1,sel=inc,out=incout);
    Mux16(a=incout,b=in,sel=load,out=loadout);
    Mux16(a=loadout,b=false,sel=reset,out=regout);

    Register(in=regout,load=true,out=loop,out=out);
}
~~~
![](https://github.com/Selesfia/co110a/blob/master/Images/PC.png)

Image Reference: https://nand2tetris-hdl.github.io/