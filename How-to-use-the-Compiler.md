This guide shows how to use the compiler "funwapc".
The compler tranlsate a funW@P program (.fun) into a fsharp program (.fs).

* download the latest release [latest release](https://github.com/MCSN-project2014/APproject/releases) of funW@P and unzip the folder where do you want.

* with cd command enter in the folder of the funW@P release. Run the ```.\funwapc.exe``` , it displays the command options of the compiler. 

* Insert the name(if is in the current dicrectory) or the path of the source program to be compiled plus the options . ```example  .\funwapc.exe  sourceprogram.fun -o outputfile ```

If you want run the generated file:

* open the generated output file (.fs) in a new f# project ( with visual studio or mono-develop).

* add the references to the funwaputility library. Add References(aggiungi riferimento) -> browse (sfoglia) and choose the __funwaputility.dll__  present in /bin in the funW@P release folder.

* run the project.