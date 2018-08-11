
chengfilenamebyfileconfig is used to change the current directory files name.

the oldfilename.txt should contain the names needed changing.

the newfilename.txt contain the new names that the old change to.

**the oldfilename.txt contains:**

line 1:text1.txt

line 2:text2.txt

line 3:dir1\text1.txt

line 4:dir1\in1dir1\text1.txt

line 5:dir1\in1dir1\in2dir1\text1.txt

line 6:dir1\in1dir1\in2dir2\text1.txt

line 7:dir1\in1dir2\text1.txt

line 8:dir2\text1.txt

line 9:

**the newfilename.txt contains:**

line 1:changetext1.txt

line 2:changetext2.txt

line 3:dir1\changetext1.txt

line 4:dir1\in1dir1\changetext1.txt

line 5:dir1\in1dir1\in2dir1\changetext1.txt

line 6:dir1\in1dir1\in2dir2\changetext1.txt

line 7:dir1\in1dir2\changetext1.txt

line 8:dir2\changetext1.txt

line 9:

**both files need the last line to make the line 8 contain '\n'.**