# Bit
~~~
CHIP Bit {
    IN in, load;
    OUT out;

    PARTS:
    // Put your code here:

    Mux(a=dffOut, b=in, sel=load, out=muxOut);
    DFF(in=muxOut, out=dffOut, out=out);
}
~~~
![](https://github.com/Selesfia/co110a/blob/master/Images/Bit.jpg)

# Register
~~~
CHIP Register {
    IN in[16], load;
    OUT out[16];

    PARTS:
    // Put your code here:

    Bit(in=in[15], load=load, out=out[15]);
    Bit(in=in[14], load=load, out=out[14]);
    Bit(in=in[13], load=load, out=out[13]);
    Bit(in=in[12], load=load, out=out[12]);
    Bit(in=in[11], load=load, out=out[11]);
    Bit(in=in[10], load=load, out=out[10]);
    Bit(in=in[9], load=load, out=out[9]);
    Bit(in=in[8], load=load, out=out[8]);
    Bit(in=in[7], load=load, out=out[7]);
    Bit(in=in[6], load=load, out=out[6]);
    Bit(in=in[5], load=load, out=out[5]);
    Bit(in=in[4], load=load, out=out[4]);
    Bit(in=in[3], load=load, out=out[3]);
    Bit(in=in[2], load=load, out=out[2]);
    Bit(in=in[1], load=load, out=out[1]);
    Bit(in=in[0], load=load, out=out[0]);
}
~~~
![](https://github.com/Selesfia/co110a/blob/master/Images/Register.jpg)

# RAM8
~~~
CHIP RAM8 {
    IN in[16], load, address[3];
    OUT out[16];

    PARTS:
    // Put your code here:

    DMux8Way(in=load,sel=address[0..2],a=loadA,b=loadB,c=loadC,d=loadD,e=loadE,f=loadF,g=loadG,h=loadH);
    Register(in=in, load=loadA, out=outA);
    Register(in=in, load=loadB, out=outB);
    Register(in=in, load=loadC, out=outC);
    Register(in=in, load=loadD, out=outD);
    Register(in=in, load=loadE, out=outE);
    Register(in=in, load=loadF, out=outF);
    Register(in=in, load=loadG, out=outG);
    Register(in=in, load=loadH, out=outH);

    Mux8Way16(a=outA, b=outB, c=outC, d=outD, e=outE, f=outF, g=outG, h=outH, sel=address[0..2], out=out);
}
~~~
![](https://github.com/Selesfia/co110a/blob/master/Images/RAM8.jpg)