**Welcome to the GaussPlot wiki!**

## 
***

**DEPENDENCIES**

* 1. Python 2.7+ (I use python 3.4)
* 2. Windows (may work on linux, havent tested it.). 
* 3. Gaussian 09 Computational Software Suite Output files. 
* 4. Matplotlib module.
* 5. Tkinter GUI module.

**NOTE:** Currently only works with non extrapolative methods, working on integrating the option to select for finding energies when an extrapolation is done within Gaussian.

**HOW IT WORKS**

The program will first ask you for the # of steps in the reaction path, it then uses this information in a 
formula to determine the number of energy points along the reaction coordinate. For instance, if 2 is entered we can go up and down the "hill's" in either direction so in total there will be 5 points e.g. Reactants --> [TS1] ---> Intermediate ---> [TS2] ---> Products. Similarly if there is only 1 step, then there are 3 total points along the reaction path e.g. Reactants ---> [TS1] ---> Products. It then simply asks for the # of files at each point along the coordinate and compiles the files into a list. The program iterates through the list of files and searches each file by taking every single word and value from the file and again puts them into a list. The program flips the list and takes the first occurrence of 'Free' and the energy value after it. Since, Free energy is always the last value printed from the --Thermochemistry-- section it is able to easily find the value for the free energy of formation. It then uses a formula to determine the free energy change at each point along the reaction path, the calculation rounds the atomic units to 4 decimal places to remove noise from the quantum mechanical calculation and then converts it into kcal/mol. From there the free energy change is determined at each step and plotted with the matplotlib library.      

**TUTORIAL**

    * Steps in the reaction refers to the number of transition sates or
    energy barriers to the reaction process. The first entity the 
    program prompts for.
    
    * The program will then ask the user for the number of files at each 
    successive step along the reaction path (reaction coordinate), and then give the user
    a prompt to open the Gaussian output file. Note: The program only reads .out extensions,
    thus if you have a .log file, rename it to .out!
 
    * Below is an example of how to properly enter the information:
       
                                [C]
                                ____       [E]
                               |    |     ____
                               |    |    |    |  F
                          _____|    |    |    |_____
                          A + B     |    |
                                    |____|     
                                      D
    ----------------------------------------------------------------------
    -------------------------------EXAMPLE--------------------------------
    ----------------------------------------------------------------------
    1) The reaction above has 2 transition states, so the first prompt we
    enter  is 2.
    2) The 1st point on the reaction coordinate is A+B, enter the number of files at this point.
    3) Next we are at the first TS which is [C], enter the number of files here.
    4) Again we are now at D so enter the number of Files. 
    5) Rinse and repeat until you are at the last step of the reaction path.
    
    * The program calculates the free energy change at each point and prints
      the results for the user using matplotlib. The program sets A+B as the
      zero-point! 
    ----------------------------------------------------------------------
    ----------------------------------------------------------------------
