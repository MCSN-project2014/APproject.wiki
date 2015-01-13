This step-by-step guide shows how to use the funW@P-to-F# translator **funwapc**, which compiles a funW@P program (.fun) into an F# program (.fs). Simply follow the instructions below:

* download the latest release [latest release](https://github.com/MCSN-project2014/APproject/releases) of funW@P and unzip the folder where you can find it

* within that folder (cd command) run the __.\funwapc.exe__, the console will display the options for the translator

* type in the path of the source program to be compiled followed by the desired options. ```example  .\funwapc.exe  sourceprogram.fun -o outputfile ```

In order to run the F# file, this what one has to do:

* open the output file (.fs) in a new F# project (both visual studio or mono-develop do the job)

* add the **funwaputility** library to the solution references. Add References -> Browse (sfoglia) -> select the __funwaputility.dll__  stored in /bin, inside the funW@P release folder

* run the F# project.