## Mendelian Simulation
Course Name: Object-Oriented C++
; Spring 2018

### Assignment
You are to write a simulation program to demonstrate the processes of inheritance incorporating the Mendelian laws of genetics. The design and implementation of this program must follow object-oriented design principles.

### Requirements
1. The simulation shall be able to define two "parent" organisms and their genotype for a test run. Data defining an organism shall consist of a name (given as a _genus species_, such as _Pisum sativum_), the number of genes in the genotype to be studied, and data defining each gene. All data defining the two organisms shall be read from a data file which will be provided. The format of the data file is given below. A parser class that can be used to read the data file will also be provided.
2. The simulation shall represent the genotype of an organism as a list of any number of genes. A gene will contain, at a minimum, the following information:
  * A brief description of the trait, e.g. "Plant stature".
  * The specific phenotypes (displayed traits) represented by each allele of this gene, e.g. "tall" and "dwarf".
  * An indicator as to which trait is the dominant trait.
  * A character to represent each allele. Note: A capital letter shall be used to represent a dominant trait and its corresponding lower case letter to represent the recessive trait of the pair.
3. After reading all data defining two parent organisms, the simulation shall then query the user for the number of offspring to generate. This can be in the range of 1 to 1000. A Mendelian cross between the two organisms shall then be performed and the results shall be printed on the screen. 


**Preliminary Class Diagram, Class Outline, and Functionality Outline are included in Documentation folder.**