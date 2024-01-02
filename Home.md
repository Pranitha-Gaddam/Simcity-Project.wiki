<h3>High-Level Description</h3>
The program begins by getting the name of the config file from the user. Once given a valid name, the config file is read, saving its contents to appropriate variables. After that, if valid, the region file is read. The region layout is stored in a 2 dimensional vector. The members of the vector are structures named Cell that store the information about the cell. This information includes the cells character,  population, whether or not the cell is next to power, how many adjacent cells have a greater than or equal population to its own population, the total population of adjacent cells, the pollution of the cell, the cells position in the vector, and whether or not the cell was updated in a given time step. Once all the data is read in from the files, the initial state of, and the information about, the city is printed. Each cell is checked for power, and the time increment loop is started.

First, the commercial function is run. It loops through the city vector and if it encounters a commercial cell, its population is checked. If cell population is 0, the function checks if it is next to a powerline or has at least 1 adjacent cell with a population of at least 1. If either of the conditions are satisfied, 1 worker and 1 good are assigned to a job and the cell's population is increased by 1 in the next time step. Similarly, if a commercial cell's population is found to be 1, it checks if there are at least 2 adjacent cells with population >=1 and if true, 1 worker and 1 good are assigned to increase the cell's population by 1 in the next timestep.
After the commercial function, the industrial function is run. If the population of an industrial cell is increased, the total goods is increased by one. Commercial cells get priority over industrial cells, so when more goods become available, the commercial function is run again. The city vector is looped through one more time at the end of the industrial function and goods are added for all the cells that did not get updated that turn.
The residential function is run after the commercial and industrial functions to avoid having to check if the residential cells were updated in the current step.
Once all the cells are updated, the city is printed to the screen if the step is a multiple of the refresh rate. Each cell is checked to see if it was updated that turn. If any cells were updated the updated state of the cells are reset back to false, and the adjacent population of each cell is totaled. If no cells were updated or if the maximum number of steps has been reached, the program precedes to the final output.
The final state of the region is printed to the screen. The total population for the region and the population of each major cell type are printed as well. After that, the pollution functions are run. First the pollution of the industrial cells is set to equal their population. Then the pollution for cells adjacent to industrial cells is calculated. Finally, the pollution of the cells not adjacent to industrial cells is calculated. The final state of the city with pollution is printed to the screen.
The user is prompted for the coordinates of a subsection of the city. If given bounds are valid, the total population for the residential, industrial, and commercial cells within the bounds are printed. The total pollution within the given bounds is also printed.



<h3>Input</h3>
The user can input the config file as either a command line argument or after prompted by the program. The file name gets stored into a string. The config file name, as well as, the variables for the region file name, the max number of steps, and the refresh rate, get passed to the readConfigFile function. This function tries to open the config file. If it fails to do so, the user is prompted for the file name again. The variables are read in from the file using getline, and the max steps and refresh rate are converted to ints.
Once the config file is read, the same variables are passed to the readRegionFile function, along with the 2D Cell vector, named city. The function tries to open the region file. If that fails, the user is informed the file name was invalid and the program ends. If it succeeds, the function creates a Cell vector, named city_row, to store a row of the city into. Line by line, data is pulled from the region file. A new object is added to the Cell vector and the cell character is stored in the cell_type variable. The first two variables from the input are erased and the process is repeated until the input is empty. At that point, city_row is placed into the city vector and city_row is erased. Each row is read in until the region file is empty.
The number of rows and columns are saved for use by other functions later. The city vector is then looped through. Each cell has its adjacent cells checked for either a ‘T’ or a ‘P’ to see if they have power. If they are, their next_to_power variable is set to true. 

<h3>Residential</h3>
<h4>Purpose</h4>
The purpose of this function is to generate the population during the simulation. The population is a key factor in determining the flow of the simulation. It provides the simulation with workers that are sent to other sections of the sim. Without this function the simulation stalls.
<h4>Storage and Maintenance</h4>
The data was mainly stored in lists and vectors. These data structures are relatively easy to implement and are flexible. They were of type struct Cell which housed all the information of the said cell. Vectors were mainly used for tracking the city and traversing each 'cell'. The lists on the other hand were for certain cells only that would have their data altered. Most of the time lists and vectors would work hand in hand. If a list was needed then so was a vector. That made organization simple and made maintenance just as simple. Maintenance is low for structures like lists and vectors unless the type is of pointer type. Then it would need to be cleaned up and make sure there are no rogue pointers.
<h4>The Functions</h4>
This function had three .h and .cpp files. Two of the .h files are the Person and Persons files. This deals with the creation of the population and the ability to give them jobs. Person has a constructor that creates the said person with all its attributes like name, job, residential zone, etc. Persons is the class that helps integrate person into a data structure. It has two functions one that adds a person and one that gives a person a job. It uses a vector of pointers that is of type person. There is not much I/O manipulation with this class portion of the function.
The other .h file is for the main Residential function that grows the population. This file does not hold much importance or have any usage since it was created after work had already been done to the .cpp file. That .cpp file holds the main two functions to increase the population, popSize0() and popSize1To4(). Size0 takes a list as its only parameter and 1To4 takes two parameters which are the city (2D vector) and the residential list (list). Using the arguments provided the functions (that are of type list) iterate through the list, create copies of the data within its nodes, manipulate the data if conditions are met, insert into a new list, and return that list to be used for the next region state.

Using a temporary struct Cell variable it copies the iterator which points to the cell. Using that info we access the cells variables and check them against the condition. If it is adjacent to a power line and has a population of zero then it will be allowed to increase its population by one in the next region state for example. Then the updated information is stored in a new list and returned once the iteration is over. The file has many helper functions such as finding adjacent cells for calculating if conditions were met and finding cells in the city of type residential. The adjacent cell function would take the city and the specific index where this cell was located within the city. It then test the indexes with four if statements, that if met gets that cell’s population and adds it to the pop variable. The variable holds the sum of all adjacent cells population. The variable can be used to determine if the four cells have the right population to upgrade the cell they are adjacent for. 


<h3>Industrial</h3>

<h4>Purpose</h4>
The industrial function is responsible for creating workers for the program, along with providing goods to the commercial zone. It is also used to produce pollution.

<h4>Data Management</h4>
In the program, data is accessed using a two-dimensional vector that represents the city. This vector is passed by reference to the industrial function, which uses it to access each cell in the vector along with its surrounding adjacent cells. The vector is also used to update the population count, and the number of workers is also passed by reference for updating. Each cell in the vector can have up to eight adjacent cells around it, forming a three by three matrix. To efficiently check and update the count of adjacent cells, I implemented a function called isAdjacent(). This function iterates through the right, left, top, and bottom of the matrix, updating the count of adjacent cells around the current index using variables x and y to keep track of the cell being checked. The naming of the variables as x and y helps in understanding and managing the adjacent cells and their counts effectively.

<h4>Functionality of the component</h4>
The industrial section uses a .h and .cpp file with four functions. Industrial(), isAdjacent(), available(), and industrialPopulation().

The Industrial() function takes a two dimensional vector of cell structs representing the city, as well as the number of rows and columns of the city, and the number of available workers as input parameters. The function iterates over each cell in the city and checks if it is of industrial type, which is represented as an ‘I’, and if it meets certain conditions for adding workers to it. If the population of a cell is zero, it checks if the cell is adjacent to a powerline or has one adjacent cell with population greater than or equal to one, and if the number of available workers is greater than or equal to two. If these conditions are met, the function calls the “available” function to set the availability of the current cell to true and decrements the number of workers.

The isAdjacent() function takes the parameters, the city, the number of rows, the number of columns, the x and y coordinates, and a required number of adjacent cells with a population greater than or equal to 1 as input parameters. It checks the adjacent cells around the index for if they have a population greater than or equal to 1, and returns true if the count of the adjacent cells is greater than or equal to the number of cells that are found. Being accessed in this function are the top cells, left cells, right cells, and the bottom cells using the coordinates to check said side, which includes the diagonal cells as well.

The available() function takes a reference to the cell struct and the number of available workers as the parameters. This function sets the availability of the input cell to true and decrements the number of available workers, if the number of available workers is greater than zero.

The industrialPopulation() function takes the parameters, the city, number of rows, and the number of columns. This calculates the total industrial population in the city by iterating over each cell and summing up the population of cells of industrial type, which is represented by an ‘I’.   

 


<h3>Commercial</h3>
<h4>Purpose</h4>
The Commercial section of the program is responsible for keeping track of the Commercial cells in the city. The Commercial cells increase their population based on their adjacent cells and the number of goods and workers available.
<h4>Data Management</h4>
The 2d vector of the city is passed by reference to the Commercial function, so data of each Commercial cell and their adjacent cells is obtained this way. The number of goods and workers are also passed by reference, to be able to edit them when necessary.
The number of rows and columns in the city, represented by 'cityRows' and 'cityCols' respectively, are obtained from main and used to access adjacent cells' indices more efficiently. Within the adjPopulation() function, the adjacent cells are assumed to be represented as follows, for better interpretation:
    l1      m1      r1
    l2     Cell     r2
    l3      m2      r3
The cell types of each of the adjacent cells are stored in 8 different character variables, and a counter of integer type keeps track of the number of adjacent cells with a population of at least 1.
Functionality of the component
The Commercial section of the program comprises three functions- Commercial(), adjPopulation(), and available().

<h5>Commercial()</h5>
This is the primary function of the Commercial component, called by the main file. This function obtains the reference of the city 2d vector, number of goods, unemployed workers, and numeric values of the city's rows and columns. It iterates through the city to check for Commercial cells. When a commercial cell is found, it checks for two different cases.
Case 1: Cell has a population of 0 If the cell's 'next_to_power' boolean value is set to true, or if there is at least one adjacent cell with population >=1, the available() function is called and the population of the cell is increased by 1.
Case 2: Cell has a population of 1 The adjPopulation() function is called to check if there are at least 2 adjacent cells with population >=1. If true, the available() function is called and the cell population is increased by 1.

<h5>adjPopulation()</h5>
This function checks the population of all 8 adjacent cells of the current cell. The city 2d vector, its number of rows and columns, the indices of the current cell, and the number of adjacent cells to be found are passed to the function. As shown in the Data Management section, the 8 cells are assumed to be represented by r1,r2,r3,m1,m2,l1,l2,l3. A counter of integer type is initially set to zero and incremented every time an adjacent cell of population >=1 is found. At the end of the function, if count is greater than the number of adjacent cells to be found, the function returns true.

<h5>available()</h5>
After all conditions are met to increase the population of a Commercial cell, this function is called. The current cell of type struct, number of goods, and number of workers are all passed by reference to this function. If there is at least 1 good and 1 worker available, a boolean member of the struct named 'updated_this_step' is set to true. At the end of the timestep, this boolean value is checked and the population of the cell is increased by 1 if true. Since 1 good and 1 worker has been used to increase the cell's population, the number of goods and workers are decreased by 1 each.

<h3>Pollution</h3>
<h4>Purpose</h4>
The pollution component is responsible for the simulation of pollution in the city. Once the final state of the region has been achieved, the pollution functions are called, updating and spreading pollution through adjacent cells. Additionally, a function exists that calculates the sum of pollution within a user-specified region.

<h4>Data Management</h4>
Within the pollution functions, most data is passed from main(). The functions primarily work with the 2D vector containing all cells within the city. The amount of rows and columns that make up the vector are also passed for the spreading functions, to make iteration through adjacent cells easier.
Within the updatePollution() function, the pollution values for industrial cells are updated to match the population of the cell. This function works after being passed the list of industrial cells by reference.
Within pollutionSpreadSrc() and pollutionSpreadAdj(), the 2D vector and number of rows/columns are used to check cells adjacent to those with pollution, and update their pollution values accordingly. The 2D vector is passed by reference.
sumPollution() uses the 2D vector of the city and user-passed bounds to generate the sum of pollution within a region.

<h4>Functionality</h4>
There are 4 primary functions in the pollution component: updatePollution(), pollutionSpreadSrc(), pollutionSpreadAdj(), and sumPollution().
updatePollution() is passed as the 2D vector of the city by reference. It iterates through the vector, checking the population value of each cell and setting the pollution value equal to the population.
pollutionSpreadSrc() is passed the 2D vector of the city by reference, as well as the size of the vector. It then iterates through the vector, and upon getting to an industrial cell, checks all adjacent cells. If those cells are not industrial, the pollution value is compared. If the pollution value of the adjacent cell is at least 2 less than the source industrial cell, the adjacent cell's pollution value is set to the source cell's pollution value, - 1. Likewise, a case is built in where if the source value has decreased, the adjacent value will be decreased.
pollutionSpreadAdj() functions largely the same as pollutionSpreadSrc(). It is passed the same values from main(), but this time, rather than searching for industrial cells, it checks non-industrial cells. The function iterates through each cell's adjacent members, updating the pollution value similarly to in pollutionSpreadSrc().
sumPollution() is passed the city vector and the bounds of the region the user inputted to have analyzed. It then iterates through the region of the vector, adding the pollution values to an integer variable before returning it to main() as the result of the total pollution in the region.

<h3>Output</h3>
At the conclusion of each time step, the equation step_count % refresh_rate is run and if that equals 0, the current state of the city, along with the available workers and goods, is printed to the screen.
Once the time increments are completed, the city is looped through and if a cell has a population of 0, its letter is printed to the screen, otherwise, its population is printed. The total population is printed. A function called sumPopulation takes in the city vector, bounds of the area to sum the population of, and the letter of the cells whose population is to be summed. The function loops through the given bounds and if a cell’s letter equals the parameter letter, its population is added to a total that is then returned by the function. The residential, industrial, and commercial populations are printed. The pollution functions, mentioned previously, are run. After they conclude, the pollution of the city is printed. The city vector is looped through. For the industrial cells, they’re pollution is printed. For non industrial cells, their letter is printed followed by their pollution level in parenthesis. If a cell has no pollution, just its letter is printed. The sum of all the pollution levels is then printed.
Now the user is prompted to input bounds formatted as inclusive coordinates (x,x)(x,x). A regex match, "^((\\(\\d+,\\d+\\)){2})$", is checked against the input to ensure that it is formatted correctly. If it isn’t, the user is asked again for the coordinates. If it is valid, the first parenthesis is erased. The first integer is taken by creating a substring until the comma, and then converting the substring to an int. The process of erasing non-digits, putting the digits into a substring and converting the substring to an int is repeated until all 4 values are read. The given bounds are checked to make sure they are within the bounds of the city. If they are not, the user is prompted to enter them again. If they are, the program continues.
The same sumPopulation is used as before except this time it is given the user-inputed bounds instead of the cities bounds. The pollution within the bounds is also totaled and printed.



<h3>Additional Functionality</h3>

<li>Test if power-lines actually connect to a power plant</li>
<li>Adding certain types of structures commonly found within residential areas. Things like houses, apartments, mobile homes, etc</li>
<li>Predict the type of politics one would have in a region based on their surroundings, and calculate the outcome of elections</li>
<li>Have a certain quota of goods that must be met otherwise the function stops.</li>
<li>Simulate pollution spread via wind</li>

<h3>Data Storage</h3>

Individual cells will be stored in a Cell struct loosely defined as follows

Struct ActiveCell
{
>        cell type (‘R’, ‘C’, ‘I’)
>        population
>        next to power
>        number of adjacent cells
>        adjacent cell population
>        pollution level
>        cell position
}

Each cell group will be stored in a linked list that orders it from highest priority to lowest priority. That priority gets updated each time iteration

The region as a whole will be stored in a 2D vector.

Variables will need to be shared between all cells. That will be handled either by scope or passing the needed variables to the necessary functions. These variables are:
Has a change occurred this step
Total population
Total available/unemployed population
Total goods
Total pollution
 

makeShelter(): Will create one of possibly 3 shelter options. a person will be added to said structure until it is full then it will move on to another structure. The generation of the shelter will be random

Predicting the type of politics one would have in a region based on their surroundings, and calculating the outcome of elections:
Commercial and Industrial cells are assumed to be republic dominant and Residential cells are assumed to be more democratic dominant.
The dimensions according to which the city should split up into multiple regions are decided based on the size of the city.
Each region in the city is classified as either a republican region or a democratic region, based on whether there are more republican dominant cells or democratic dominant cells.
The outcome of the elections is decided by comparing the number of republic regions to the number of democratic regions, and the party with a higher number of regions in their favor ultimately wins the elections.
Note: The criteria for a cell being democratic or republic might change in the future, to make the elections fairer.

pollutionSpreadWind: Uses RNG to determine a wind direction and strength, and spreads pollution based on those factors

