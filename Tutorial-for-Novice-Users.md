This page aims to explain how to run qAlgorithms from the terminal to those with no experience with command line tools. 

Before you can begin processing, make sure to download all four required files linked in the readme. 

The directory in which you set up qAlgorithms should look like this:

![folder_setup](https://github.com/user-attachments/assets/6095cebb-23f2-4d6b-815c-b36b0eeba826)

Next, locate the files which you want to process. As an example, we will process one file by specifying the directory 
in which it is saved. qAlgorithms can only process .mzML files, not .mzXML, at the moment.

![data_dir](https://github.com/user-attachments/assets/cb26d62d-f844-4968-a17d-2cd2250749d1)

To run qAlgorithms, you have to start it from powershell. Double-clicking the .exe will not do anything. You can start powershell by entering "powershell" into the field where the location of your current folder is shown:

![powershell_text](https://github.com/user-attachments/assets/199c0422-8219-46a6-9f8c-60f5886d4904)

Press "enter" to run powershell in the qAlgorithms directory.
![powershell_open](https://github.com/user-attachments/assets/7d83cf39-1aa2-421a-8ca5-c53916f038bd)

Note that in powershell, you can not move the cursor with the mouse like in a text editor, so use the arrow keys.

You can now start qAlgorithms. To make sure the program works, first enter the command `./qAlgorithms.exe -h` and press "enter" to execute it:

![help_output](https://github.com/user-attachments/assets/ba68033f-2c4a-44e8-a9ae-89238217e7af)

If the help menu appears, qAlgorithms will (probably) work on your system.

We can now process the file mentioned above. To this end, run qAlgorithms with **input location**, **output location** and **output type** specified.
* The input location is specified with the `-i` argument. Enter the path to the file or the directory of files you want to process. 
* The output location is a directory specified with the `-o` argument. Your results will be saved to this location as .csv files.
* The output type allows you to print intermediate results into separate files. To print the feature list, use '-pf'. For further options, refer to the manual page printed with `./qAlgorithms -help`.

You can click and drag the input and output locations instead of typing them out. Execute the command by pressing "enter":

![process_command](https://github.com/user-attachments/assets/1a950ee1-407a-4fd1-8f32-1b31837e365f)

If the program runs successfully, a log message will be printed to the terminal. The output path is also included in the log message. In this case, it is the same directory in which we have our input file saved:

![output_dir](https://github.com/user-attachments/assets/a66b3ef4-d8ee-4e0d-8be5-5864474a7b33)

You can also use the `*` character as a wildcard when selecting the input path. Assuming you have a directory which contains samples, blanks and standard mixtures, but you only want to process the standards for now, you can write: 

`./qAlgorithms.exe -i ./your_data/*_std* -o . -pf`
 
Wildcards obviously only work for selecting the input files, since multiple output locations are not supported by qAlgorithms.

---