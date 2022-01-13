# Mult
~~~
@2	//GO TO FINAL ANSWER BOX
M=0	//ZERO ANS BOX

@0
D=M
@END
D;JEQ	//IF ONE PRODUCT IS ZERO

@1
D=M
@END
D;JEQ	//IF ONE PRODUCT IS ZERO

@0	//NOT NECESSARY
D=M	//
@3	//
M=D	//ONLY TO KEEP THE NUMBERS BEING MUTLIPLED


(LOOP)
@1	//GET 2ND NUM
D=M	//D HAS 2ND NUM

@2	//GO TO FINAL ANSWER BOX
M=D+M	//RAM[2] NOW HAS 2ND NUMBER + ITS PREVIOUS VALUE

@3	//GET 1ST NUM
M=M-1	//1ST NUM-1

D=M	//IDK WHY D NEEDS TO =M?
@LOOP	//WHERE TO JUMP TO
D;JGT	//JUMP		    (WHY CANT THIS BE M;JGT?)


(END)
@END
0;JMP	//FOREVER LOOP
~~~
![](https://github.com/Selesfia/co110a/blob/master/Images/Mult.PNG)

# Fill
~~~
@8192 //total repeat for changing the screen (n)
	D=A
	@0
	M=D //put n in RAM[0]
	@24576
	D=M
	@18
	D;JNE //if detect keyboard input, jump to line * 18
	@0 //else, start loop for white screen
	D=M //current n
	M=M-1 //next n value = current n - 1
	@0
	D;JEQ //if n equal to zero, break the loop
	@16383
	A=D+A // go to RAM[16383 + n]
	M=0 //set RAM[16383 + n] value into 0 (white screen)
	@8
	0;JMP //repeat the loop
	@0 //(line * 18) start loop for black screen
	D=M
	M=M-1
	@0
	D;JEQ
	@24576
	A=A-D // go to RAM[24576 - n]
	M=-1 //set RAM[24576 - n] value into -1 (black screen)
	@18
	0;JMP //repeat the loop
~~~
![](https://github.com/Selesfia/co110a/blob/master/Images/Fill.PNG)

Reference Code: <p> https://github.com/NubletZ/co109a/blob/master/HW/9/Fill.asm
                <p> https://people.duke.edu/~nts9/asmtoml/Mult.asm
                <p> https://www.youtube.com/watch?v=q0JfmAZCDVs&t=576s