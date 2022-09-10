## Introduction to command line and file types

Most tools used for bioinformatic analysis are freely distributed by independent researchers or groups, for non-profit use. Most programs are developed for use on a UNIX system (Linux and Mac operating systems), due to their greater transparency for creating new ones and the ease of using different programming languages. They usually do not have a graphical interface, with the use of written commands (command line) being required to tell the system what we want to do. There are several ways to “talk” to the computer, but here we are going to see commands in a simple language called “bash”. Our online server uses an operating system called Ubuntu, which is one of the most used Linux distributions. When used on a regular computer, it has a graphical interface very similar to Apple's operating system. Let's see some basic commands and how to operate some programs today.

### Understanding your Google Cloud Computing server account
When you log into the server, you will automatically be at the “home” of your account. This is your home page, and it's where you can save and create files, install programs and make permanent changes. On that server, your home path is /home/user_name (where user_name will be your email address).

### Understanding how commands work:
Whenever we use a command, we first type the name of the command, followed by options that can modify the command, and then the file that is the object of the command. The use of spaces is essential to delimit where each thing starts and ends:

**blah -a -P blergh.txt**

Where **blah** is the command, **-a** and **-P** are options and **blergh.txt** is the file.
 
Command line is case sensitive, so blergh.txt and BLERGH.txt would be different files in this case.

### Some basic commands
Now that you're logged into the server, let's learn some basic commands:

- first, to see the contents of your home directory, use the command `ls` (list). `./` means "in this directory".
```
ls ./
```
- there is a file called “README-cloudshell.txt” in your home, we can use the text viewer called `less` to see its contents of this file. 
```
less README-cloudshell.txt
```
- when finished, press the “q” (quit) key to exit the viewer

- to create a new directory (or folder) where we will install our programs, use the command `mkdir` (make directory). You can then use `ls` to check its contents (should be empty). The option `-lh` in the list command gives you more detailed information about the contents, like file size, permissions, etc.
```
mkdir programs
ls programs
ls -lh programs
```

- to move between directories, we use the command `cd` (change directory).
```
cd programs
```
- to move back one directory, we use `..`.
```
cd ..
```
- if we need to create text files within the server, we can use the text editor `vim`, followed by the name of the file we want to create.
```
vim test.txt
```
- this command will create a file and open the text editor. To edit this file, press the `i` key to switch to “insert” mode. Type something. To save the changes you made, first press `ESC` (to exit insert mode), and then type `:wq` (write and quit).

- to see the path of the directory you are in, use `pwd`.

- to remove files, we use the `rm` (remove) command. Be very careful, because there are no backsies in command line, once something is deleted, it is gone. The option `-r` is used when removing directories.
```
rm test.txt
rm -r programs
```
- when we need to check details about the usage of a command, we can access the manual using `man`. Press `q` to exit.
```
man ls
```
- to decompress files, use the `unzip` command. Check the contents of your directory again. You should have a pair of fastq files. 
```
unzip reads.zip
ls ./
```

### Installing and running Trimmomatic
Trimmomatic is a program that checks all the sequencing reads for their quality and trims parts of reads and whole reads if they don't meet quality requirements.

The first step is move to your `programs` directory, and then use the `wget` command to download the program files from their website. Then we use `unzip` to decompress the file we donwloaded.
```
cd programs
wget http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/Trimmomatic-0.39.zip
unzip Trimmomatic-0.39.zip
```
Use the `ls` command to check the contents of the `Trimmomatic-0.39` folder. You should see a file with the termination `.jar`. This means the program is written in the language `java`, and gives us a hint on how to run the program.
Now we will use Trimmomatic to scan the pair of fastq files and do a quality trimming. The sufix `.gz` on the fastq means that the files are compressed, which is not a problem for this program. The command line is a bit long.
```
java -jar /home/user_name/programs/Trimmomatic-0.39/trimmomatic-0.39.jar PE cms2_S20_L001_R1_001_split1.fastq.gz cms2_S20_L001_R2_001_split1.fastq.gz cms2_S20_L001_R1_001_split1.fastq.gz.tp.fastq cms2_S20_L001_R1_001_split1.fastq.gz.tunp.fastq cms2_S20_L001_R2_001_split1.fastq.gz.tp.fastq cms2_S20_L001_R2_001_split1.fastq.gz.tunp.fastq ILLUMINACLIP:/home/user_name/programs/Trimmomatic-0.39/adapters/TruSeq3-PE.fa:2:30:10 LEADING:20 TRAILING:20 SLIDINGWINDOW:5:20 MINLEN:36
```
Let's understand this better. First, we are using the command `java -jar` because the executable is written in java. Then, we are using full paths to the program file `(/home/user_name/programs/Trimmomatic-0.39/trimmomatic-0.39.jar)`. The `PE` option is the Trimmomatic option that indicate paired-end files (meaning we have a forward and reverse reading file for each sample). We first list the two original files `R1` and `R2`, then a file with the ending `tp` and another with the ending `tunp` for `R1` and the same for `R2`. The files ending in `tp` are the cleaned trimmed and paired files, which are the ones we want to keep. The `tunp` files are reads that could not be paired. They can be useful for specific analysis. The rest of the command line are the trimming parameters. `ILLUMINACLIP` points to a file that contains sequences for different Illumina adaptors that need to be trimmed. `LEADING` and `TRAILING` indicate that the beginning and ending of reads should be trimmed when a base with a certain phred score is found. `SLIDINGWINDOW` is the mode the program will got through each windown and `MINLEN` means that reads shorter than the specified will be completely removed.  

If you use the `ls` command in your directory now, you can see the results of the run. We can use the program `FastQC` in a computer with a graphic interface to do a before/after of the trimming. The trimmed files are now ready for assembly. 


