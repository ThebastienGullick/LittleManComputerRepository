<h1> My Little Man Computer Repository</h1>
<p> Made for me to store and record my learning of assembly and put it on internet to help you </p>
<p> This repositry was made for https://www.peterhigginson.co.uk/lmc</p>
<hr>
<h2>navigation of this reposrity</h2>
<p align="center">
  <a href="/demos">Little Man Computer Project Demos</a> -
  <a href="/my guide to assembly code ">My guide to writing in assembly</a> -
  <a href="/BigProjects">Big projects I made In assembly</a> 
  
</p>
<hr>
<h2>Main Commands</h2>
<p> I didn't make this directly for others but realised it could help other so the first thing I want to state is all the commands and how they work 
as I feel there arnt a lot of good resorces explaining assembly code well. If you go in my demos I have explained fully what every line does</p>
<table border="1">
    <tr>
        <th>Code</th>
        <th>Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>0</td>
        <td>HLT</td>
        <td>Stop (Little Man has a rest).</td>
    </tr>
    <tr>
        <td>1</td>
        <td>ADD</td>
        <td>Add the contents of the memory address to the Accumulator.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>SUB</td>
        <td>Subtract the contents of the memory address from the Accumulator.</td>
    </tr>
    <tr>
        <td>3</td>
        <td>STA or STO</td>
        <td>Store the value in the Accumulator in the memory address given.</td>
    </tr>
    <tr>
        <td>4</td>
        <td>Unused</td>
        <td>This code is unused and gives an error.</td>
    </tr>
    <tr>
        <td>5</td>
        <td>LDA</td>
        <td>Load the Accumulator with the contents of the memory address given.</td>
    </tr>
    <tr>
        <td>6</td>
        <td>BRA</td>
        <td>Branch - use the address given as the address of the next instruction.</td>
    </tr>
    <tr>
        <td>7</td>
        <td>BRZ</td>
        <td>Branch to the address given if the Accumulator is zero.</td>
    </tr>
    <tr>
        <td>8</td>
        <td>BRP</td>
        <td>Branch to the address given if the Accumulator is zero or positive.</td>
    </tr>
    <tr>
        <td>9</td>
        <td>INP or OUT</td>
        <td>Input or Output. Take from Input if address is 1, copy to Output if address is 2.</td>
    </tr>
    <tr>
        <td>9</td>
        <td>OTC</td>
        <td>Output accumulator as a character if address is 22. (Non-standard instruction).</td>
    </tr>
    <tr>
        <td></td>
        <td>DAT</td>
        <td>Used to indicate a location that contains data.</td>
    </tr>
</table>
