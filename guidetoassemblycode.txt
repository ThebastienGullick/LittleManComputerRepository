
 	Code	Name	         Description	 
 	 0	 	HLT	   	       Stop (Little Man has a rest).	 
 	 1	 	ADD	 	         Add the contents of the memory address to the Accumulator	 
 	 2	 	SUB	 	         Subtract the contents of the memory address from the Accumulator	 
 	 3	 	STA or STO	 	Store the value in the Accumulator in the memory address given.	 
 	 4	 	 	 	          This code is unused and gives an error.	 
 	 5	 	LDA	 	        Load the Accumulator with the contents of the memory address given	 
 	 6	 	BRA	        	Branch - use the address given as the address of the next instruction	 
 	 7	 	BRZ	        	Branch to the address given if the Accumulator is zero	 
 	 8	 	BRP	        	Branch to the address given if the Accumulator is zero or positive	 
 	 9	 	INP or OUT	 	Input or Output. Take from Input if address is 1, copy to Output if address is 2.	 
 	 9	 	OTC	        	Output accumulator as a character if address is 22. (Non-standard instruction)	 
 	 	 	  DAT	 	         Used to indicate a location that contains data.


add	Output the sum of two numbers. Requests input twice.	 
add/subtr	Input three numbers. Output the sum of the first two and the third minus the first.	 
ascii	ASCII stands for American Standard Code for Information Interchange and is the way of encoding characters so they can be stored and manipulated by computers. The original code used the numbers 33 to 126 to represent printable characters and 0-31 and 127 to represent control functions. 32 is used for space and is normally considered a printable character (even though you cannot print it). The only useful control function on the LMC is 10 for newline. This program outputs the numbers 32 to 126 as characters.	 
ascii table	Prints a number, a space and then the corresponding character for numbers 32 to 96. Above 99 the 4 characters per line output limit becomes a problem but you could remove the space and change max to go further.

Key points from: https://peterhigginson.co.uk/lmc/help_new.html
