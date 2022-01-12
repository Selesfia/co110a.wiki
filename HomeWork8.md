# CPU
~~~
CHIP CPU {

    IN  inM[16],         // M value input  (M = contents of RAM[A])
        instruction[16], // Instruction for execution
        reset;           // Signals whether to re-start the current
                         // program (reset==1) or continue executing
                         // the current program (reset==0).

    OUT outM[16],        // M value output
        writeM,          // Write to M? 
        addressM[15],    // Address in data memory (of M)
        pc[15];          // address of next instruction

    PARTS:
    // Put your code here:

    Not(in=instruction[15], out=ainst);
    Not(in=ainst, out=cinst);

    //A Register
    And(a=cinst, b=instruction[5], out=computea);
    Mux16(a=instruction, b=alu, sel=instruction[15], out=newa);
    Or(a=ainst, b=computea, out=loada);
    ARegister(in=newa, load=loada, out=a);

    //D Register 
    And(a=instruction[4], b=cinst, out=loadd);
    DRegister(in=alu, load=loadd, out=d);

    //ALU 
    Mux16(a=a, b=inM, sel=instruction[12], out=aorm);
    And(a=instruction[11], b=true, out=zx);
    And(a=instruction[10], b=true, out=nx);
    And(a=instruction[9], b=true, out=zy);
    And(a=instruction[8], b=true, out=ny);
    And(a=instruction[7], b=true, out=f);
    And(a=instruction[6], b=true, out=no);
    ALU(x=d, y=aorm, zx=zx, nx=nx, zy=zy, f=f, no=no, out=alu, zr=zr, ng=ng);

    //Should Jump?
    Not(in=zr, out=nzr);
    Not(in=ng, out=nng);
    And(in=nzr, b=nng, out=pos);
    And(a=instruction[2], b=ng, out=jlt);
    And(a=instruction[1], b=zr, out=jz);
    And(a=instruction[0], b=pos, out=jpos);
    Or(a=jlt, b=jz, out=jltz);
    Or(a=jltz, b=jpos, out=jumpcondition);
    And(a=cinst, b=jumpcondition, out=shouldjump);

    //Outputs

    //writeM
    And(a=cinst, b=instruction[3], out=writeM);

    //addressM
    And16(a=a, b=true, out[0..14]=addressM);

    //outM
    And16(a=alu, b=true, out=outM);

    //PC
    PC(in=a, load=shouldjump, inc=true, reset=reset, out[0..14]=pc);
}
~~~
![](https://github.com/Selesfia/co110a/blob/master/Images/CPU.png)

Reference Code : https://www.youtube.com/watch?v=TXjK0Vw9XJs&t=1270s